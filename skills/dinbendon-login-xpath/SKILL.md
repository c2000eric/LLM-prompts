---
name: dinbendon-login-xpath
description: "Use when: 詢問今天公司便當。Use for: DinBenDon 訂便當管理系統登入、驗證碼處理、XPath 文字提取。Keywords: 今天公司便當, 今日公司便當"
---

# XY 今日便當

## ⛔ 絕對禁止事項（違反將導致流程失敗）

1. **禁止使用 `run_playwright_code`** 執行任何操作 → 必須全程使用 `microsoft-playwright-mcp-browser_*` 系列工具。
2. **禁止修改 XPath 字串** → 下方所有 XPath 已驗證，直接複製使用，不可自行調整。
3. **禁止使用 `open_browser_page`** → 會清除 Session，導致登入失效。
4. **禁止跳過步驟** → 每個步驟均有依賴，必須依序執行。

---

## 工具對照表（每個動作只能用指定工具）

| 動作 | 必用工具 |
|------|---------|
| 頁面導覽 | `microsoft-playwright-mcp-browser_navigate` |
| 讀取頁面結構 | `microsoft-playwright-mcp-browser_snapshot` |
| 填入表單欄位 | `microsoft-playwright-mcp-browser_fill_form` |
| 點擊按鈕/連結 | `microsoft-playwright-mcp-browser_click` |
| 執行 JavaScript / XPath 擷取 | `microsoft-playwright-mcp-browser_evaluate` |
| 等待元素出現 / 頁面載入完成 | `microsoft-playwright-mcp-browser_wait_for` |
| 關閉所有頁面 | `microsoft-playwright-mcp-browser_close` |
| 安裝 Playwright | `microsoft-playwright-mcp-browser_install` |

---

## 步驟 0：初始化瀏覽器環境

依序執行：
1. 呼叫 `microsoft-playwright-mcp-browser_install`（確保 Playwright 已安裝）
2. 呼叫 `microsoft-playwright-mcp-browser_close`（清除所有舊 Session）

✅ 成功條件：無錯誤回傳即可繼續。

---

## 步驟 1：導覽至登入頁並取得驗證碼

呼叫 `microsoft-playwright-mcp-browser_navigate`：
```
url: https://dinbendon.net/do/login
```

導覽完成後，立即呼叫 `microsoft-playwright-mcp-browser_snapshot` 讀取頁面結構。

### 1-A：從 Snapshot 找到驗證碼題目並計算答案

Snapshot 中找含有以下任一格式的文字：

| 介面語言 | 格式範例 | 計算方式 |
|----------|----------|----------|
| 中文 | `23 加 3 等於` | 23 + 3 = **26** |
| 英文 | `10+9=` | 10 + 9 = **19** |

> 規則：只有加法，直接算出整數結果，記下備用（後續填入驗證碼欄位）。

✅ 成功條件：取得一個整數驗證碼答案。

---

## 步驟 2：填入登入表單

呼叫 `microsoft-playwright-mcp-browser_fill_form`。

### 2-A：從 Snapshot 定位三個欄位的 ref

從上一步的 Snapshot 中找：
- `textbox` 且標籤/placeholder 包含「帳號」或「username」→ 此為帳號欄 ref
- `textbox` 且標籤/placeholder 包含「密碼」或「password」→ 此為密碼欄 ref
- `textbox` 且標籤/placeholder 包含「驗證碼」或數字題目旁的輸入框 → 此為驗證碼欄 ref

> ⚠️ ref 編號每次載入後都會變動，**不可沿用舊的 ref 值**，每次必須從最新 Snapshot 讀取。

### 2-B：填入欄位值

| 欄位 | 值 |
|------|----|
| 帳號 | `Lunchorder` |
| 密碼 | `idoido` |
| 驗證碼 | 步驟 1 計算的整數結果 |

> ℹ️ 若系統已記住帳號（帳號欄已有值），仍補填密碼和驗證碼即可。

### 2-C：點擊登入

呼叫 `microsoft-playwright-mcp-browser_click`，點擊 Snapshot 中的「登入」按鈕（ref 從 Snapshot 讀取）。

✅ 成功條件：頁面標題包含 `訂便當管理系統 DinBenDon` 且出現「登出」連結。

❌ 若失敗（仍在登入頁）：重新從步驟 1 開始（驗證碼已過期，需重新計算）。

---

## 步驟 3：處理登入後彈窗

呼叫 `microsoft-playwright-mcp-browser_snapshot` 取得快照。

- **IF** Snapshot 中出現含「確定」按鈕的對話框 → 呼叫 `microsoft-playwright-mcp-browser_click` 點擊「確定」
- **ELSE** → 直接進入步驟 4，不做任何操作

---

## 步驟 4：導覽至主頁並等待頁面完全載入

呼叫 `microsoft-playwright-mcp-browser_navigate`：
```
url: https://dinbendon.net/do/
```

導覽後，**必須**呼叫 `microsoft-playwright-mcp-browser_wait_for` 等待分頁列元素出現：
```
selector: /html/body/div[1]/div[2]/div[3]/div[1]/ul/li[2]/a
waitForType: visible
```

> ⚠️ 若 `wait_for` 逾時（元素未出現），呼叫 `microsoft-playwright-mcp-browser_snapshot` 確認當前頁面狀態。若已跳回登入頁則重新從步驟 1 執行。

✅ 成功條件：`wait_for` 回傳成功（分頁連結已可見），再繼續步驟 5。

---

## 步驟 5：切換至今日訂單分頁

呼叫 `microsoft-playwright-mcp-browser_evaluate`，參數如下：

```
function: () => {
  const node = document.evaluate(
    '/html/body/div[1]/div[2]/div[3]/div[1]/ul/li[2]/a',
    document, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null
  ).singleNodeValue;
  if (node) node.click();
  return node ? '已點擊' : '找不到連結';
}
```

✅ 成功條件：回傳值為 `已點擊`。

❌ 若回傳 `找不到連結`：呼叫 `microsoft-playwright-mcp-browser_snapshot` 確認頁面狀態，若已跳回登入頁則重新從步驟 1 執行。

---

## 步驟 6：擷取今日便當店家與狀態

呼叫 `microsoft-playwright-mcp-browser_evaluate`，參數如下：

```
function: () => {
  const getText = (xpath) => {
    const result = document.evaluate(
      xpath, document, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null
    );
    const node = result.singleNodeValue;
    return node ? node.textContent.trim() : '找不到元素';
  };
  const shop   = getText('/html/body/div[1]/div[2]/div[3]/div[3]/table/tbody/tr/td[1]/table/tbody/tr[1]/td[4]/span');
  const status = getText('/html/body/div[1]/div[2]/div[3]/div[3]/table/tbody/tr/td[1]/table/tbody/tr[1]/td[5]/span');
  return `${shop} -- (${status})`;
}
```

✅ 成功條件：回傳非空字串，格式為 `{店家名稱} -- ({狀態})`。

範例：`好YOUNG港味燒臘 -- (訂購中)`

❌ 若回傳 `找不到元素`：
1. 先呼叫 `microsoft-playwright-mcp-browser_snapshot` 確認頁面是否正確
2. 確認步驟 5 的分頁是否已成功點擊切換
3. 若仍失敗，重新執行步驟 5 再試一次

---

## 步驟 7：輸出結果

將步驟 6 的回傳值直接告知使用者：

> 今日便當：**{店家名稱}**，目前狀態：**{狀態}**

---

## 完整執行序列（快速參考）

```
[0] microsoft-playwright-mcp-browser_install
[0] microsoft-playwright-mcp-browser_close
[1] microsoft-playwright-mcp-browser_navigate → https://dinbendon.net/do/login
[1] microsoft-playwright-mcp-browser_snapshot → 讀驗證碼並計算答案
[2] microsoft-playwright-mcp-browser_fill_form → 帳號/密碼/驗證碼（ref 從 Snapshot 取得）
[2] microsoft-playwright-mcp-browser_click → 登入按鈕
[3] microsoft-playwright-mcp-browser_snapshot → 判斷是否有彈窗
[3] IF 有「確定」按鈕 → microsoft-playwright-mcp-browser_click 點「確定」
[4] microsoft-playwright-mcp-browser_navigate → https://dinbendon.net/do/
[4] microsoft-playwright-mcp-browser_wait_for → selector: li[2]/a，waitForType: visible（確認頁面完全載入）
[5] microsoft-playwright-mcp-browser_evaluate → 點擊 li[2]/a 分頁
[6] microsoft-playwright-mcp-browser_evaluate → 擷取 td[4]/span（店家）+ td[5]/span（狀態）
[7] 輸出結果給使用者
```

---

## 錯誤排查速查

| 現象 | 原因 | 處置 |
|------|------|------|
| 步驟 2 後仍在登入頁 | 驗證碼計算錯誤或填錯欄位 | 從步驟 1 重新開始 |
| 步驟 6 回傳「找不到元素」 | 分頁未切換或 Session 失效 | 確認步驟 5 是否成功；若 Session 失效則從步驟 1 重新登入 |
| 任何步驟後頁面跳回登入頁 | Session 中斷 | 從步驟 1 重新登入，禁止使用 `open_browser_page` |
| evaluate 報錯 | 使用了錯誤工具 | 確認使用 `microsoft-playwright-mcp-browser_evaluate`，禁止用 `run_playwright_code` |
