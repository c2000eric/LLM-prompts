---
name: dinbendon2
description: "Use when: 查詢 DinBenDon 快速訂單管理清單第一筆資料。Use for: 登入 DinBenDon、處理驗證碼、點擊快速訂單管理分頁、讀取 table manageSections_panels_2_orders 第一筆訂單。Keywords: 快速訂單, 訂單管理, dinbendon 訂單清單"
---

# DinBenDon 快速訂單管理第一筆資料

## ⛔ 絕對禁止事項

1. 禁止使用 `run_playwright_code`，全程只用 `microsoft-playwright-mcp-browser_*` 工具。
2. 禁止跳步驟，每步均有依賴，必須依序執行。
3. 禁止沿用舊 ref 值，ref 每次頁面載入後都會變動，必須從最新 snapshot 讀取。

---

## 工具對照表

| 動作 | 工具 |
|------|------|
| 頁面導覽 | `microsoft-playwright-mcp-browser_navigate` |
| 讀取頁面結構 | `microsoft-playwright-mcp-browser_snapshot` |
| 填入表單欄位 | `microsoft-playwright-mcp-browser_fill_form` |
| 點擊按鈕/連結 | `microsoft-playwright-mcp-browser_click` |
| 執行 JavaScript | `microsoft-playwright-mcp-browser_evaluate` |
| 關閉頁面 | `microsoft-playwright-mcp-browser_close` |

---

## 步驟 0：初始化瀏覽器

依序執行：
1. `microsoft-playwright-mcp-browser_close`（清除舊 Session）

✅ 無錯誤即可繼續。

---

## 步驟 1：導覽至登入頁並讀取驗證碼

呼叫 `microsoft-playwright-mcp-browser_navigate`：

```text
url: https://dinbendon.net/do/login
```

導覽後立即呼叫 `microsoft-playwright-mcp-browser_snapshot`。

### 1-A：計算驗證碼

從 snapshot 找符合以下格式的文字，計算整數答案：

| 介面語言 | 格式範例 | 計算方式 |
|----------|----------|----------|
| 中文 | `23 加 3 等於` | 23 + 3 = **26** |
| 英文 | `0＋9＝` | 0 + 9 = **9** |

規則：只有加法，結果為正整數，記下備用。

✅ 取得整數答案即成功。

---

## 步驟 2：填入登入表單並送出

### 2-A：從 snapshot 找 ref

| 欄位 | 識別方式 |
|------|---------|
| 帳號 | 標籤含「帳號」的 textbox |
| 密碼 | 標籤含「密碼」的 textbox |
| 驗證碼 | 數字題目旁的空白 textbox |

### 2-B：填入值

```text
microsoft-playwright-mcp-browser_fill_form fields:

- name: 帳號,   type: textbox, ref: <從snapshot取得>, value: Lunchorder
- name: 密碼,   type: textbox, ref: <從snapshot取得>, value: idoido
- name: 驗證碼, type: textbox, ref: <從snapshot取得>, value: <步驟1計算的整數>
```

### 2-C：點擊登入

```text
microsoft-playwright-mcp-browser_click ref: <snapshot 中「登入」button 的 ref>
```

✅ 成功條件：Page Title 包含 `Lunchorder - 訂便當管理系統 DinBenDon`。  
❌ 失敗（仍在登入頁）：重回步驟 1，驗證碼已過期需重算。

---

## 步驟 3：處理登入後彈窗（選擇性）

呼叫 `microsoft-playwright-mcp-browser_snapshot`：
- **IF** snapshot 出現含「確定」的對話框 → `microsoft-playwright-mcp-browser_click` 點「確定」
- **ELSE** → 直接進步驟 4

---

## 步驟 4：點擊「快速訂單管理」分頁

呼叫 `microsoft-playwright-mcp-browser_snapshot`，從結果中找：

- `link "快速訂單管理"`，中文介面
- `link "Order shortcut"`，英文介面

取得該 link 的 ref，然後：

```text
microsoft-playwright-mcp-browser_click
ref: <「快速訂單管理」link 的 ref>
```

✅ 成功條件：snapshot 中出現 `manageSections_panels_2_orders`。

---

## 步驟 5：擷取 table 第一筆資料

呼叫 `microsoft-playwright-mcp-browser_evaluate`：

```javascript
() => {
  const table = document.getElementById('manageSections_panels_2_orders');
  if (!table) return '找不到 table';
  const tbody = table.querySelector('tbody');
  const firstRow = tbody ? tbody.querySelector('tr') : null;
  if (!firstRow) return '沒有資料列';
  const headers = Array.from(table.querySelectorAll('thead th'))
    .map(th => th.innerText.trim());
  const cells = Array.from(firstRow.querySelectorAll('td'))
    .map(td => td.innerText.trim());
  const result = {};
  headers.forEach((h, i) => { result[h || `col_${i}`] = cells[i] || ''; });
  return JSON.stringify(result, null, 2);
}
```

✅ 成功條件：回傳含「編號」、「日期」、「負責人」、「店家」、「狀態」欄位的 JSON。

範例輸出：

```json
{
  "編號": "6386224",
  "日期": "03/26",
  "負責人": "Ariel",
  "店家": "好YOUNG港味燒臘0521",
  "狀態": "已結束",
  "管理": "管理"
}
```

❌ 若回傳找不到 table：步驟 4 分頁未切換成功，重新執行步驟 4。

---

## 步驟 6：輸出結果

將步驟 5 的 JSON 以表格形式輸出給使用者：

┌────────┬────────────┐
│ 欄位   │ 值         │
├────────┼────────────┤
│ 編號   │ {編號}     │
├────────┼────────────┤
│ 日期   │ {日期}     │
├────────┼────────────┤
│ 負責人 │ {負責人}   │
├────────┼────────────┤
│ 店家   │ {店家}     │
├────────┼────────────┤
│ 狀態   │ {狀態}     │
└────────┴────────────┘

---

## 完整執行序列（GPT-5 mini 快速參考）

```text
[0] browser_close
[1] browser_navigate  → https://dinbendon.net/do/login
[1] browser_snapshot  → 讀驗證碼計算答案
[2] browser_fill_form → 帳號=Lunchorder / 密碼=idoido / 驗證碼=<計算值>（ref 從 snapshot 取）
[2] browser_click     → 「登入」button ref
[3] browser_snapshot  → 判斷是否有彈窗「確定」
[3] IF 有「確定」→ browser_click 點「確定」
[4] browser_snapshot  → 找「快速訂單管理」link ref
[4] browser_click     → 點「快速訂單管理」
[5] browser_evaluate  → 執行 JS 擷取 table#manageSections_panels_2_orders 第一列
[6] 輸出表格給使用者
```

---

## 錯誤速查表

| 現象 | 原因 | 處置 |
|------|------|------|
| 步驟 2 後仍在登入頁 | 驗證碼錯誤或 ref 過期 | 從步驟 1 重新開始 |
| 步驟 5 回傳「找不到 table」 | 分頁未切換 | 重新執行步驟 4 |
| 步驟 5 回傳「沒有資料列」 | 該分頁無訂單資料 | 直接回覆使用者「目前無訂單」 |
| 任何步驟後跳回登入頁 | Session 中斷 | 從步驟 1 重新登入 |