---
agent: ''
description: 啟動 Worktree 工作區執行獨立開發工作。
argument-hint: <name>
---

# 啟動 Worktree 工作區

- 建立 worktree 工作區，若沒有提供名稱，可先詢問使用者是否要自訂 worktree / 分支名稱，再建立。
  - 使用者沒有偏好時，依任務內容自動命名，命名規則為 `copilot/xxx`。
- 同時也要有一個同名的 git branch，若沒有則建立。
- 工作過程請參考 `../instructions/windwalker.instructions.md`
