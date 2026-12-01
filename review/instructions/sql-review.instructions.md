# SQL 語法審查

## SQL 審查

審查程式碼與 migration 中的 SQL 效能。建議新增索引前，先檢查 `resources/migrations/` 內的索引與鍵。

- 確認該欄位尚未被既有索引、主鍵或唯一鍵涵蓋。索引前綴也算數（例如 `addIndex(['user_id', 'role_id'])` 已涵蓋 `user_id`）。
- 當查詢同時使用 `WHERE` 與 `ORDER BY` 時，建議複合索引：等值條件欄位在前，範圍或排序欄位在後。
- 標記大表上的 `SELECT *`，以及沒有 `LIMIT` 的無上限查詢。
- 標記在 `WHERE` 中對索引欄位套用函數（例如 `DATE(created)`），因為會導致無法使用索引。
- 標記前導萬用字元的 `LIKE '%x'`，以及跨不同欄位的 `OR`，這類寫法通常無法使用索引。
- 標記迴圈中的 N+1 查詢模式。
- 需要新增索引時，指出應修改的 migration 檔案，並沿用專案的 `$schema->addIndex()` 或 `$schema->addUniqueKey()` 寫法。
- 效能問題用 Low 的嚴重度標記，因為索引可以後續補上。若是邏輯錯誤或資料完整性問題，則使用 High 或 Medium。

```php
// Existing: addUniqueKey(['user_id', 'org_id'])
// Query: WHERE org_id = ? AND user_id = ? ORDER BY created DESC
// Suggest: addIndex(['org_id', 'user_id', 'created'])
```
