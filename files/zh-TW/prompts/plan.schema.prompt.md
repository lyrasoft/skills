---
agent: ""
description: "計畫系統需要的初始資料表結構"
---

# 計畫系統需要的初始資料表結構

本指令主要針對 LYRASOFT 常見的專案慣例與 Windwalker 框架的資料庫操作方式，提供一個統一的規範與建議。
產出來的 Schema 通常會是 yml 文件，日後可以透過 `windwalker mig:from xxx.yml` 指令產生 migrations 檔案與 Entities。

## 步驟

- 可以由 sub-agent 執行，主 agent 負責檢核其製作品質與成果。
- 依照此文件執行所有步驟 <https://lyrasoft.atlassian.net/wiki/x/OAAWZg>
- 額外參考
  - 資料表設計原則與 `mig:from` 指令 Skill: <https://lyrasoft.atlassian.net/wiki/x/AQCNow>
- 完成後，將 yml 檔案存放在 `.agents/plans/db/`。

# 驗證

- 依照此文件執行檢核 <https://lyrasoft.atlassian.net/wiki/x/OAAWZg>
