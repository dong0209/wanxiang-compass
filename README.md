# 萬象羅盤

東西方命理工具一站全收：紫微斗數、八字、西洋星盤、大六壬、奇門遁甲、七政四餘、人類圖、塔羅、雷諾曼、盧恩、六爻、梅花易數、求籤擲筊、萬年曆與擇日、風水羅盤、生命靈數、周公解夢、命例管理與小百科。

- 網站：<https://dong0209.github.io/wanxiang-compass/>
- 職涯深度報告與會員功能在另一個網站 [職運羅盤](https://dong0209.github.io/fortune-telling/)（專案 [fortune-telling](https://github.com/dong0209/fortune-telling)）。本專案從該專案的 `feature/all-in-one-platform` 分支（PR #17）拆出。

## 架構

- `docs/`：純前端網站，由 GitHub Pages 發布（main 分支的 `/docs`）。單頁應用，以 `#/路由` 切換模組；沒有伺服器、沒有登入，資料只存在使用者瀏覽器。
  - `assets/hub/`：各功能頁面模組；`assets/lib/`：計算；`assets/data/`：文字資料；`assets/vendor/`：第三方函式庫。
  - `sw.js`：離線快取。新增或改名檔案時要加進快取清單，並更新 `VERSION`。
- `tests/`：`cd tests && npm ci && npm test`。
- `app/`：Capacitor 打包 Android／iOS 的設定（尚未實際打包）。
- `scripts/vendor/`：重新產生 `docs/assets/vendor/` 的建置腳本。

## 授權與來源

開源元件：lunar-javascript、iztro、astronomy-engine（MIT）、OpenCC（Apache-2.0）、html2canvas（MIT）、Unihan 筆畫資料（Unicode License）；出生地資料：GeoNames（CC BY 4.0）。各元件授權檔在 `docs/assets/vendor/`。古籍引文出處列在各資料檔的來源欄位。
