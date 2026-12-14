# 編寫指引的指引

## 目的

當使用者要求將某些規則加入 `instruction`、`skills` 或 `docs` 時，這不表示要全部塞進 `instructions`。正確做法是依照規則的性質與使用頻率，將內容拆分到最適合的位置。

## 分類原則

當使用者要求「把規則加到 instruction / skills / docs」時，判斷方式依據:

- `instructions`：repository-level 規則與內容分流說明
- `skills`：共用技能與模板，原則上不可修改，除非使用者明確指示。
- `docs`：長篇文件與範本
  - 專案根目錄 `README.md` 不需編寫功能文件，可放置到 `../docs/` 內

詳細介紹可參考 `../main.instructions.md#指引文件目錄說明`

## 編輯原則

- 檔案連結:
  - 重要的檔案連結或指引，使用 `路徑` (反引號包裹) 格式。
  - 需要搭配標題時，可用 markdown 格式: `[顯示文字](路徑)` 連結
  - @link 格式用於直接引入展開文件內容時
  - 所有檔案路徑或是相對路徑，皆以 `./` 開頭，若沒有 `./` 開頭則為專案根目錄起始的路徑
  - 遠端網址連結使用 `<URL>` 格式。
- 條列式說明，不需要太多前因後果 (除非該行為有特定情境或限制)
- 避免敏感資訊、產品機密、部署設定與金鑰

### Skills 編寫原則

請見公開規範文件:
- <https://www.skillsdirectory.com/docs/writing-effective-skills> Writing Effective Skills
- <https://www.skillsdirectory.com/docs/skill-md-format> Skill MD Format
- <https://www.skillsdirectory.com/docs/skill-file-structure> Skill File Structure

## 驗證

- 內容仍然是 markdown-only
- 指引維持簡潔、條列式、可擴充，避免冗長敘述
- 詳細的專案功能與規格說明放置到 `./docs/` 內
- skills 皆是外部安裝的，不可變動 skills，除非使用者指示修改或編寫共用 skills。
