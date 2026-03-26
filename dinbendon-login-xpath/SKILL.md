---
name: dinbendon-login-xpath
description: "Use when: 詢問今天公司便當。Use for: DinBenDon 訂便當管理系統登入、驗證碼處理、XPath 文字提取。Keywords: 今天公司便當, 今日公司便當"
---

# XY 今日便當

## 前置步驟：以無痕模式啟動瀏覽器

在所有步驟開始前，必須先使用 `mcp_microsoft_pla_browser_install` 確保 Playwright 已安裝，再以無痕模式啟動瀏覽器以避免舊 Session / Cookie 干擾：

```javascript
// 使用 mcp_microsoft_pla_browser_run_code 強制以無痕模式開啟新頁面
() => {
  // Playwright MCP 啟動時加入 --incognito 參數（Chromium）
}
```

> **設定方式**：在 VS Code `settings.json` 或 MCP 設定檔中，將 Playwright MCP 的 `launchOptions` 設定如下，強制每次使用無痕模式：
>
> ```json
> "mcp": {
>   "servers": {
>     "playwright": {
>       "type": "stdio",
>       "command": "npx",
>       "args": ["@playwright/mcp@latest"],
>       "env": {},
>       "launchOptions": {
>         "args": ["--incognito"]
>       }
>     }
>   }
> }
> ```
>
> 若 MCP 設定不支援 `launchOptions`，則在每次流程開始時呼叫 `mcp_microsoft_pla_browser_close` 關閉所有現有頁面，再重新 `mcp_microsoft_pla_browser_navigate`，達到清除 Session 的效果。

## 步驟一：導覽至登入頁並讀取驗證碼

使用 `mcp_microsoft_pla_browser_navigate` 前往登入頁，從 Snapshot 讀取驗證碼題目。

```
URL: https://dinbendon.net/do/login
```

驗證碼欄位格式有兩種：
- **中文介面**：`X 加 Y 等於`（例：`23 加 3 等於` → 答案 26）
- **英文介面**：`X+Y=`（例：`10+9=` → 答案 19）

計算加法後填入答案。

## 步驟二：填入表單並登入

使用 `mcp_microsoft_pla_browser_fill_form` 同時填入三個欄位：

| 欄位 | ref | 值 |
|------|-----|----|
| 帳號 | e45（帳號 textbox） | `Lunchorder` |
| 密碼 | e49（密碼 textbox） | `idoido` |
| 驗證碼 | e53（驗證碼 textbox） | 計算結果 |

> **注意**：每次重新載入頁面後 ref 編號可能變動，務必以最新 Snapshot 的 ref 為準。
> 系統有「記住帳號」功能，若已記住則帳號欄位會自動填入，只需補密碼和驗證碼。

使用 `mcp_microsoft_pla_browser_click` 點擊「登入」按鈕（ref: 登入 button）。

登入成功的判斷：頁面標題變為 `{帳號名稱} - 訂便當管理系統 DinBenDon`，導覽列出現「登出」連結。

### 登入後彈窗處理

登入成功後，系統有時會彈出公告或通知對話框。需先用 `mcp_microsoft_pla_browser_snapshot` 取得頁面快照，**若 Snapshot 中出現含「確定」按鈕的彈窗**，立即呼叫 `mcp_microsoft_pla_browser_click` 點擊「確定」略過，再繼續後續步驟。若無彈窗則直接跳過此步驟。

## 步驟三：點擊目標分頁後提取 XPath 元素文字

**擷取前**，必須先用 `mcp_microsoft_pla_browser_evaluate` 點擊以下 XPath 的連結，確保頁面切換至正確分頁：

```javascript
() => {
  const node = document.evaluate(
    '/html/body/div[1]/div[2]/div[3]/div[1]/ul/li[2]/a',
    document, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null
  ).singleNodeValue;
  if (node) node.click();
  return node ? '已點擊' : '找不到連結';
}
```

點擊後再執行下方 evaluate 擷取店家與狀態。

**務必使用 `mcp_microsoft_pla_browser_evaluate`**（而非 `run_playwright_code`），並以 `function` 參數傳入箭頭函式。

同時擷取兩個欄位（店家、狀態），合併後回傳：

```javascript
() => {
  const getText = (xpath) => {
    const result = document.evaluate(
      xpath, document, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null
    );
    const node = result.singleNodeValue;
    return node ? node.textContent.trim() : '找不到元素';
  };
  const shop   = getText('/html/body/div[1]/div[2]/div[3]/div[3]/table/tbody/tr/td[1]/table/tbody/tr/td[4]/span');
  const status = getText('/html/body/div[1]/div[2]/div[3]/div[3]/table/tbody/tr/td[1]/table/tbody/tr/td[5]/span');
  return `${shop} -- (${status})`;
}
```

回傳格式範例：`好YOUNG港味燒臘 -- (訂購中)`

### 關鍵注意事項

1. **工具選擇**：XPath 提取必須用 `mcp_microsoft_pla_browser_evaluate`，`function` 參數接受 `() => { ... }` 格式。
   - ❌ `run_playwright_code` 中的 `page.evaluate()` 對此網站無效（Session 記憶體問題）。
   - ✅ `mcp_microsoft_pla_browser_evaluate` 直接在當前頁面上下文執行。

2. **Session 保持**：若中途呼叫了其他導覽工具（如 `open_browser_page`），可能導致 Session 失效回到登入頁，需重新登入。登入後直接用 `mcp_microsoft_pla_browser_navigate` 前往主頁 `/do/`。

3. **找不到元素的排查**：
   - 確認目前頁面 URL 是否為目標頁面（非登入頁）。
   - 若 XPath 包含動態內容（如 iframe），需先確認元素是否在主文件中（非 iframe 內）。
   - 用 `mcp_microsoft_pla_browser_snapshot` 確認頁面結構後再調整 XPath。

## 範例：完整流程

```
1. mcp_microsoft_pla_browser_navigate → https://dinbendon.net/do/login
2. 讀取 Snapshot，找到驗證碼（例：「11+8=」→ 19）
3. mcp_microsoft_pla_browser_fill_form → 帳號: Lunchorder（固定）, 密碼: idoido（固定）, 驗證碼: 19（當次計算）
4. mcp_microsoft_pla_browser_click → 登入按鈕
4.5. mcp_microsoft_pla_browser_snapshot → 確認是否有彈窗；若有「確定」按鈕則 mcp_microsoft_pla_browser_click 點擊略過
5. mcp_microsoft_pla_browser_navigate → https://dinbendon.net/do/
5.5. mcp_microsoft_pla_browser_evaluate → 點擊分頁連結：
   function: () => {
     const node = document.evaluate(
       '/html/body/div[1]/div[2]/div[3]/div[1]/ul/li[2]/a',
       document, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null
     ).singleNodeValue;
     if (node) node.click();
     return node ? '已點擊' : '找不到連結';
   }
6. mcp_microsoft_pla_browser_evaluate → 擷取店家與狀態：
   function: () => {
     const getText = (xpath) => {
       const result = document.evaluate(
         xpath, document, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null
       );
       const node = result.singleNodeValue;
       return node ? node.textContent.trim() : '找不到元素';
     };
     const shop   = getText('/html/body/div[1]/div[2]/div[3]/div[3]/table/tbody/tr/td[1]/table/tbody/tr/td[4]/span');
     const status = getText('/html/body/div[1]/div[2]/div[3]/div[3]/table/tbody/tr/td[1]/table/tbody/tr/td[5]/span');
     return `${shop} -- (${status})`;
   }
   → 結果："好YOUNG港味燒臘 -- (訂購中)"
```
