# carboninventory-pages

碳溯 Carbon Explorer(原專案代號 CarbonInventory)的公開靜態網站,透過 GitHub Pages 託管:

- [`index.html`](index.html) — 中文首頁
- [`en.html`](en.html) — 英文首頁(係數查證方法論、Scope 涵蓋範圍、實機截圖、架構圖)
- [`carbon-data-request.html`](carbon-data-request.html) — 文章:客戶要我提供碳排放數據,小公司該怎麼做?
- [`privacy.html`](privacy.html) — 隱私權政策(Play 商店上架要求的公開網址,**網址不可變動**)
- [`style.css`](style.css)、[`img/`](img) — 中文首頁與文章共用的樣式和圖片
- [`video/`](video) — 首頁的示範影片(電腦看橫式、手機看直式)

啟用 GitHub Pages 後,對應網址為:

```
https://<你的帳號>.github.io/carboninventory-pages/
https://<你的帳號>.github.io/carboninventory-pages/privacy.html
```

## 說明

這個 repo **只放靜態網頁**,不包含 app 原始碼——app 本身是獨立的私有 repo。
不依賴外部資源或建置流程,直接透過 GitHub Pages 託管即可。改了 `style.css` 要把網頁裡的 `?v=` 加一,避免讀到舊快取。

內容若有更新(例如係数資料庫增減、隱私權政策條款變動),直接編輯對應的 HTML 檔案、
commit、push 即可,GitHub Pages 會自動重新部署。
