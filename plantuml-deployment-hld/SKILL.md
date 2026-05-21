---
name: plantuml-architecture-guidelines
description: 'Use when: user asks to draw, generate, or create a PlantUML architecture diagram following specific conventions. Keywords: PlantUML 架構圖, 架構圖, architecture diagram, PlantUML 群組, package, node, database, cloud, queue, legend, 色碼, arrow color. This skill provides workspace-specific PlantUML architecture diagram conventions for service-level high-level diagrams.'
argument-hint: 'Provide service groups, persistence components, external APIs, and diagram preferences in JSON or natural language'
user-invocable: true
---

# PlantUML 架構圖繪製準則

## 簡介
- **範圍**：限定於此工作區，適用於以 PlantUML 描述服務的高階架構圖
- **用途**：產生一致性視覺與語法的高階架構圖

## 目標產出
- 符合下列規則的完整 PlantUML 文本（可直接存成 `.puml`）
- 視覺與語法一致性：服務分組使用 `package`、資料永續性使用 `database`、archive 使用 `artefact`、外部 API 使用 `cloud`、message bus 使用 `queue`
- 箭頭顏色固定採用指定色碼，並在圖內以 `legend` 說明各組別

## 核心符號規則

| 類型 | PlantUML 語法 | 範例 |
|------|---------------|------|
| 群組 (Services 分組) | `package { ... }` 包含 `node` | `package "Ingestion Collectors" { node "EC" as EC }` |
| 單一服務 | `node "Label\n(detail)" as ALIAS` | `node "ScheduleStation\n(scheduling)" as SCHED` |
| 資料永續性 | `database "Label" as ALIAS` | `database "Redis\n(RedLock)" as REDIS` |
| Archive / Sink | `artefact "Label" as ALIAS` | `artefact "Sink Archive" as SINK` |
| 外部提供者 | `cloud "Label" as ALIAS` | `cloud "Source APIs\n(EC, Iovation)" as SOURCE_APIS` |
| 訊息總線 / 佇列 | `queue "Label" as ALIAS` | `queue "Foundation Bus" as BUS` |

**命名慣例**：
- `ALIAS` 使用大寫短名（如 `SCHED`、`COLLECTORS`、`REDIS`）
- 多行標籤使用 `\n` 換行

## 箭頭顏色對應

| 色碼 | 用途 | 範例語法 |
|------|------|----------|
| `#2ca02c` | Schedule / publishing（綠） | `BUS -[#2ca02c]-> COLLECTORS` |
| `#ff7f0e` | Ingestion / API polling（橙） | `COLLECTORS <-[#ff7f0e]- SOURCE_APIS` |
| `#d62728` | Realtime / streaming（紅） | `STREAM ->[#d62728]- PROCESS` |
| `#9467bd` | Processing（紫） | `PROCESS -[#9467bd]-> DELIVERY` |
| `#8c564b` | 定時任務 / Hangfire（棕） | `SCHED -[#8c564b]-> HANGFIRE` |
| `#7f7f7f` | Delivery / Upload / Archive（灰） | `DELIVERY -[#7f7f7f]-> SINK` |

**箭頭語法範例**：
```
BUS -[#2ca02c]-> COLLECTORS : <color:#2ca02c>publish Schedule Jobs</color>
COLLECTORS <-[#ff7f0e]- SOURCE_APIS : <color:#ff7f0e>API calls / polling</color>
```

## 決策規則

### 服務分組策略
- **同組服務 ≤ 4 個**：每個服務使用獨立 `node`
- **同組服務 > 4 個**：以單一 `node` 聚合，於標籤列出所有服務名稱

```plantuml
' 4 個以下：獨立 node
package "Ingestion Collectors" {
  node "EC" as EC
  node "Iovation" as IOVATION
}

' 超過 4 個：聚合 node
package "Ingestion Collectors" {
  node "Collectors\n(EC Iovation OptaFeed RiskDataset Scout IMG)" as COLLECTORS
}
```

### 模糊處理策略
- 若不確定某元件屬於哪個群組，回傳澄清問題
- 可提供兩種輸出模式：**詳細模式**（每服務獨立 node）與**摘要模式**（同組聚合）

## 標準程式碼模板

```plantuml
@startuml ArchitectureDiagram
title {Diagram Title}
skinparam componentStyle uml2

package "Group Name" {
  node "Service\n(detail)" as ALIAS
}

database "Database\n(purpose)" as DB
artefact "Archive\n(purpose)" as SINK
cloud "External APIs\n(list)" as EXTERNAL
queue "Message Bus" as BUS

' Relationships
ALIAS -[#2ca02c]-> BUS : <color:#2ca02c>action</color>

legend right
  || High-level Group || Description ||
  | Group Name | Group purpose |
endlegend

@enduml
```

## 輸入格式

### JSON 格式
```json
{
  "title": "Diagram Title",
  "groups": {
    "Trigger Layer": ["ScheduleStation"],
    "Ingestion Collectors": ["EC", "Iovation", "OptaFeed"]
  },
  "persistence": ["Redis", "MongoDB"],
  "external_apis": ["EC", "Iovation"],
  "queues": ["Foundation Bus", "Kafka Topics"],
  "archives": ["Sink Archive"],
  "include_legend": true,
  "mode": "detailed"
}
```

### 自然語言格式
```
請產生 PlantUML 架構圖：
- 群組：Trigger Layer (ScheduleStation)、Ingestion Collectors (EC, Iovation, OptaFeed)
- 永續性：Redis, MongoDB
- 外部 API：EC, Iovation
- 包含 legend
```

## 驗收準則（Quality Checks）

- [ ] 圖中包含 `legend` 區塊，說明每個高階群組
- [ ] 服務分組使用 `package`；資料庫使用 `database`；歸檔使用 `artefact`；外部使用 `cloud`；總線使用 `queue`
- [ ] 所有互動連線顏色限定於指定 HEX 色碼（`#2ca02c`, `#ff7f0e`, `#d62728`, `#9467bd`, `#8c564b`, `#7f7f7f`）
- [ ] PlantUML 渲染無語法錯誤（可用 PlantUML CLI / server 測試）
- [ ] `ALIAS` 命名一致且無重複
- [ ] 箭頭方向正確表示資料流方向

## 範例 Prompt

### 範例 1：基本輸入
```
請依據下列輸入產生 PlantUML 架構圖（遵循 DataCollector 規則）：
- groups: {"Trigger Layer": ["ScheduleStation"], "Ingestion Collectors": ["EC","Iovation","OptaFeed"]}
- persistence: ["Redis","MongoDB"]
- external_apis: ["EC","Iovation"]
- include_legend: true

輸出要求：完整 PlantUML 檔案內容，使用 `package`、`database`、`artefact`、`cloud`、`queue`，並套用指定色碼與 legend。
```

### 範例 2：含多個服務的聚合
```
產生架構圖：
- Trigger Layer: ScheduleStation
- Ingestion Collectors: EC, Iovation, OptaFeed, RiskDataset, Scout, IMG（共 6 個，需聚合）
- Realtime: StreamService
- Processing: CSVGenerator
- Delivery: Uploader
- 永續性：Redis, MongoDB
- 訊息總線：Foundation Bus
- 包含 legend
```

### 範例 3：模糊輸入需澄清
```
"我想畫一個有 API 和資料庫的架構圖"
```
→ 回應：「請問有哪些服務群組？每個群組內有哪些具體服務？以及是否需要區分 Schedule / Ingestion / Realtime / Processing / Delivery 等類型？」
