# 提示：初始化儲存庫指引

在為儲存庫建立基本的 AI 與貢獻者指引時使用此提示。

檢視儲存庫，確認其實際用途、結構與文件模式。建立或更新指引，讓未來的貢獻者能快速了解專案。

- 建立 `.github/copilot-instructions.md` 與根目錄的 `AGENTS.md`，使用 `@` 指向 `../main.instructions.md`。
- 依照專案環境更新 `main.instructions.md` 的環境資訊。
- 編寫簡單的 `main.instructions.md` 專案介紹。
- `../instructions/architecture.instructions.md` 是專案結構說明，預設是空的，請閱讀並分析本專案的結構，並在此檔案中提供說明。
  - 如果專案規模很大，請將詳細的結構說明放到 `docs/architecture.md` 內，此檔案不需精簡條列，可詳細說明專案的目錄結構、主要模組、核心功能與相依性。 
- 根據本專案的實際情況，建立或更新 instructions 資料夾內的其他指引文件，並在 `../main.instructions.md` 中提供連結。
