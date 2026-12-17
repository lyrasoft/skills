# 圖片輸出處理

## Figma 下載的圖片

- 從 Figma 下載的圖片，請根據用途輸出合適的檔案格式。
  - 抽象圖、幾何色塊: PNG or SVG
  - 大橫幅、照片、擬真插畫等: JPG or WebP
  - 如果系統環境允許，則優先使用 WebP，可搜尋有沒有合適轉檔工具
  - 下載的圖片請依照用途採用 `[a-z0-9-]` 命名，不要使用原始 id 或編號命名。
- 如果使用者沒有 webp 轉檔環境，可以建議使用者先安裝任何 CLI webp 轉檔工具。
  - Mac `brew install webp`
  - Windows <https://developers.google.com/speed/webp/docs/precompiled?hl=zh-tw>
- 使用合適的尺寸
  - 橫幅或背景圖片最大寬度通常不需要超過 1920px
  - 依照設計稿實際版片大小輸出合適尺寸，避免使用過大的圖片塞在小尺寸在內
  - 嵌入 HTML 時注意，如果 HTML 元素比例與圖片不合，嘗試使用 cover 模式避免圖片擠壓變形
