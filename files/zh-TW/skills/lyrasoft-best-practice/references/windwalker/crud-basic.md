# MVC CRUD 編寫基本指引

Unicorn MVC 機制已經處理了大多數欄位檢查、型別轉換等，不要額外多做，保持精簡使用內建流程，請先閱讀:
  - MVC List Management: <https://windwalker.io/documentation/unicorn/mvc-crud/mvc-admin/list-management.md>
  - MVC Edit Management: <https://windwalker.io/documentation/unicorn/mvc-crud/mvc-admin/edit-management.md>
  - MVC Form Management: <https://windwalker.io/documentation/unicorn/mvc-crud/mvc-admin/form-management.md>
  - Unicorn Repository: <https://windwalker.io/documentation/unicorn/services/repository.md>
  - ListSelector: <https://windwalker.io/documentation/unicorn/services/list-selector.md>

## Services

- Service 目錄擺放 `../organizing/php-service-organizing.md`
- Service 組織 `../../../windwalker/references/knowledge/di-injection.md`

## 共用標準

- 產生器產生的模版佔位程式碼，不要刪除，除非使用者有要求。
- 遵循 `../cs/php-code-quality.md` 不要寫出簡潔但難以閱讀的程式碼。
- 3 個以內的近似欄位處理時，不要跑迴圈

## 讀取

- 後台列表
  - Repository & ListSelector 會處理過濾與欄位穿透，不需要額外做欄位檢查。

## 儲存

- Controller::save()
  - 大多數的驗證會由表單處理，使用者若沒有要求，不要多建立 methods 做額外的驗證。
  - prepareSave 用來準備 input 資料，beforeSave 用來正規化資料，afterSave 用來做額外處理，例如更新關聯表、上傳檔案、清除快取等等。
    - 事件不要 chaining，一行一行呼叫清楚
  - 一般 CRUD 不要特別拆 service ，除非有重複使用的需求，或是需要額外的複雜邏輯。
  - Entity & ORM 會處理 casting，不需要多餘的型別轉換。也不需要自己手動補預設值 `$event->data['foo'] ??= ''; // <-- 不需要`
  - 不要刻意用 `unset()` 去清理 data，交給框架層過濾。
  - SaveAction & ORM 都會嘗試讀取原始記錄，不需要自己 getItem
  - 理想上，controller 內各事件，沒有必要的話不會有多餘程式碼，這些都是框架層會處理好。
  - afterSave 內再次儲存時一定要放回 data 用 `Repository::save()` 讓 ORM 事件與 casting 正確觸發
- 單一欄位檔案上傳，請見以下文件
  - File Upload 基本操作: <https://lyrasoft.atlassian.net/wiki/x/BICedQ>
  - Windwalker Unicorn FileUploadService: <https://windwalker.io/documentation/unicorn/services/uploader/upload-service.md>
  - 交由 Upload Service 進行檔案驗證，不用自己處理類型與大小驗證

## 刪除

- 如果要透過 afterDelete 連動刪除關連表，請放至於 Entity 內部事件，避免遺漏: <https://windwalker.io/documentation/components/orm/events.md>

## Batch 與複製功能

- Batch 
  - JS: <https://windwalker.io/documentation/unicorn/javascript-frontend/ui/grid.md>
  - PHP: <https://windwalker.io/documentation/unicorn/mvc-crud/mvc-admin/list-management.md>


## 排序

- Unicorn Ordering: <https://windwalker.io/documentation/unicorn/mvc-crud/mvc-admin/ordering.md>
- LYRASOFT 排序與複合排序文件: <https://lyrasoft.atlassian.net/wiki/x/4YBhXw>
