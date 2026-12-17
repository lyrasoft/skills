# Agent 主要指引入口

## 目的

這個檔案是專案內的 Agent 指引，提供協作者與 AI agent 在專案內的操作規範與限制。

## 專案介紹

<!-- agents: 可在此填寫 -->

## 專案環境與標準值

- 程式環境
  - PHP: 8.4 up (依 `composer.json` 內的 `platform` 設定為準)
  - Node: 24 up
  - Windwalker: 4.2
<!-- agents: 檢測標準若沒有明確指令，則只能由使用者手動修改與補充 -->
- 檢測標準
  - 瀏覽器: Modern Chrome / Edge / Safari / Firefox
  - 安全: OWASP ASVS Level 2 (電子商務、會員認證等功能)
  - 顏色標準: APCA Lc 75 (下限 60)

## 專案結構

請見 `./instructions/architecture.instructions.md`

## 工作指引

- 工作任務入口: `./instructions/skills-lookup.instructions.md` - 依照任務類型尋找合適的技能與指引文件。
- Review 入口: `./instructions/review.instructions.md`
- 統一以繁體中文回應使用者。

## 指引文件目錄說明

- `README.md`：專案總覽與共用標準
  - 原則上只會在 `## 規格文件` 貼上外部連結，其他任何詳細專案功能與規格說明放置到 `./docs/` 內
- `./instructions`：repository-level 規則與內容分流說明
  - 盡可能簡短，條列式，指向任務內容到合適的文件
  - 可能根據不同任務與適用的檔案路徑切割，並用 `applyTo:` front-matter 指定適用範圍
  - 可能指向遠端文件或 MCP tools，盡可能再開始工作前搜尋並讀取任務相關的內容
  - `./instructions/README.md`：指引總覽與分段入口
- `./skills`：共用技能與模板，通常由遠端載入，原則上不可修改，除非使用者明確指示。
  - 可拆裝組合的技能，包含多步驟的工作流程、範例、腳本與資源
  - 可隨時根據需要從遠端安裝或複製貼上，用以啟動某一種能力
  - 可能根據不同的任務類型適用不同的 skills
  - `./skills/index.md`：技能總覽與分段入口
  - `./skills/<name>/references/`：技能相關的參考資料
- `./docs`：長篇文件與範本
  - 僅在需要時載入，可能是框架與函式庫說明文件、專案知識背景、操作流程 SOP 等等。
  - `./docs/index.md`：文件總覽與分段入口
- `prompts`：AI 工作流程 prompts

### docs 段落與長文件載入規則

`./docs` 可能會包含較長的說明文件，請依「需要時才載入」的原則處理，不要一開始就一次讀完整個資料夾：

- `./docs/index.md`：文件總覽與分段入口，先讀這個即可快速判斷需要看哪個文件。
- 新增 docs 類別時，請同步補充此處的段落說明，讓後續使用者知道該文件適合在哪個情境下載入。
- 若不確定要看哪個 docs，先讀 `./docs/index.md`，再依主題定位到需要的長文件。

這些段落需保持簡短、可擴充，方便未來新增新的 docs 分類而不必重寫整份指引。
