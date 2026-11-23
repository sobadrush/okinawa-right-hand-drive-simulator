# Okinawa 右駕模擬器：第三輪視覺與操作優化（2026-11-23）

- 基準版本：GitHub `main` `bf847f0`（Roger-PC，第二輪已 commit 的工作樹）
- 改前備份：`docs/backup/index.html.20261123`（SHA256 `10d0c0eac36f45e58958b8da574736ea2528aaf78f1e5034ca6c1ba8208e4dbe`，與 `bf847f0` 的 `index.html` 一致；未覆蓋 `index.html.20261122`）
- 範圍：重做玩家車外觀、車體方向燈與 HUD 同步、車外多預設視角與拖曳／縮放。遊戲關卡、計分、物理、出界判定都沒有改。這輪沒有 commit、也沒有 push。

## 1. 目標（Roger 原話，11/23 14:19 與 14:21）

1. 「CX5 不夠像實車，請仿真車的形式調整」
2. 「方向燈打了之後車體模型上的方向燈不會亮」
3. 「要如何能像你第一張圖那樣轉動視角？」
4. 「新增一個可切換各種車外視角的功能」

關於第 3 點：第一張圖的前 3/4 角度，是第二輪測試腳本覆寫相機拍的，當時遊戲裡只有車內／車後追蹤兩種視角，玩家沒辦法自己轉到那個角度。這輪已改成實際可操作：切到車外後按 C（或 👁 按鈕）選「前 3/4」，或在任一車外預設上用滑鼠／觸控拖曳旋轉、滾輪／雙指縮放。

## 2. 計畫

1. 依第二代 Mazda CX-5（KF，2017–）的原廠尺寸與線條，重做程序化車外模型；不放 Mazda 商標，不用外部 glTF
2. 按 Q／E 或畫面上的方向燈按鈕後，車外前燈、尾燈、後視鏡上的對應側方向燈要與 HUD 同步閃爍（橙色發光，不新增光源）；取消後熄滅；車內儀表方向燈一併同步
3. 車外加入拖曳環繞、縮放、重置；再加五種預設車外視角循環切換，拖曳是在目前預設上微調，重置回到該預設的原始位置

## 3. 實車參考（來源與授權）

尺寸依 Mazda 原廠車主手冊（2017 CX-5）：

| 項目 | 數值 |
|---|---|
| 全長 | 4,550 mm |
| 全寬（不含後視鏡） | 1,840 mm |
| 全高 | 1,675 mm（17 吋輪）／ 1,680 mm（19 吋輪） |
| 軸距 | 2,700 mm |
| 輪距 | 約 1,595 mm |

來源：<https://owners-manual.mazda.com/gen/en/cx-5/cx-5_8fy4ee17e/contents/10020105.html>

外觀對照用的實車照片都在 Wikimedia Commons，授權明確，但多數是 CC BY-SA（ShareAlike）。為避免把 ShareAlike 圖片放進 repo 後牽動文件授權，**實車照片沒有放進 `docs/`**，只在下面列出連結，請用瀏覽器打開，與 `docs/visual4-img/` 裡同角度的模型截圖對照。

| 角度 | 檔案 | 作者 | 授權 | 連結 |
|---|---|---|---|---|
| 側面 | Mazda CX5 2017 Seitenansicht.JPG | KarleHorn | CC BY 3.0 | https://commons.wikimedia.org/wiki/File:Mazda_CX5_2017_Seitenansicht.JPG |
| 前 3/4 | 2017 Mazda CX-5 (KF) Maxx Sport AWD wagon (2018-02-20) 01.jpg | EurovisionNim | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:2017_Mazda_CX-5_(KF)_Maxx_Sport_AWD_wagon_(2018-02-20)_01.jpg |
| 後 3/4 | 2017 Mazda CX-5 (KF) Maxx Sport AWD wagon (2018-02-20) 02.jpg | EurovisionNim | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:2017_Mazda_CX-5_(KF)_Maxx_Sport_AWD_wagon_(2018-02-20)_02.jpg |
| 正面 | 2017 Mazda CX-5 CDTi 2.2 Front.jpg | Vauxford | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:2017_Mazda_CX-5_CDTi_2.2_Front.jpg |
| 後面 | 2017 Mazda CX-5 CDTi 2.2 Rear.jpg | Vauxford | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:2017_Mazda_CX-5_CDTi_2.2_Rear.jpg |

模型對照截圖（本輪）：`ext-front34.webp`、`ext-side.webp`、`ext-rear34.webp`、`ext-front-detail.webp`、`ext-rear-detail.webp`。

這輪仍用程序化幾何，沒有引入外部 glTF。

## 4. 實際改動

`index.html`：3,211 → 3,494 行。換行維持 CRLF。

### 4.1 玩家車：更接近第二代 CX-5（KF）的比例與線條

| 部位 | 做法 |
|---|---|
| 比例 | 長 4.55 m、寬 1.84 m、高約 1.68 m（含車頂架），軸距 2.70 m，前懸約 0.96 m、後懸約 0.89 m（第二輪後懸偏長）。輪徑約 0.73 m，對應 19 吋等級 |
| 側視輪廓 | 前擋水平夾角約 38°（第二輪前擋過斜，座艙看起來像快背）。屋頂微拱，後擋較前擋直立，尾翼改成屋頂後緣的小唇，不再高高翹起 |
| 車頭 | 更斜的引擎蓋、五角水箱罩（較密的菱形網格）＋鉻框、向外延伸的銀色翼形飾條、細長後掠頭燈與上緣 LED 日行燈、中央無字圓標、銀色下護板 |
| 側面 | 完整銀色窗框、黑色 B／C 柱（浮屋頂）、黑色輪拱包圍與內襯（避免輪拱透出車漆）、側裙、門把、車身同色後視鏡、車頂架 |
| 車尾 | 橫向 L 形尾燈（側面包覆＋內圈亮環）、後擋、雙出尾管、銀色護板、車牌 |
| 車漆 | 仍是魂動紅 `#991a20`，`MeshPhysicalMaterial` + clearcoat；平滑法線保留稜線，避免車身斜紋陰影。玻璃維持深色不透明標準材質，避免 SwiftShader 下車窗發白 |
| 車牌、車輪 | 前後白底綠字中性號碼；前輪跟方向盤轉、四輪依移動距離滾動（只讀狀態） |

車內視角的引擎蓋、A 柱、儀表台有跟著新輪廓調整。車內第一人稱攝影機位置沒有改，以免影響關卡視線。

### 4.2 方向燈

- 按鍵仍是 Q（左）／ E（右），也可點 HUD 按鈕。沒有新增雙閃：原本就沒有警示燈功能，這輪沒有另外做
- 閃爍週期與原本的 tick 音效相同（約每 0.5 秒切換一次）。按下時先亮，再與 HUD、車體燈同步明滅
- 車外：對應側的前燈外側、L 形尾燈外側、後視鏡外側，使用 `emissive` 橙色材質，不新增光源。取消或自動回正後熄滅
- 車內：HUD 方向燈按鈕改由同一個 `indicatorLit` 狀態驅動（不再用獨立的 CSS 動畫，以免和車體不同步）。儀表台上也有 3D 箭頭，但可能被 HTML 方向盤擋住，主要可見的是 HUD 指示燈

### 4.3 車外視角

現有 📷 按鈕仍只負責「車內 ↔ 車外」，和預設切換分開。C 沒有被佔用，所以用 C 循環車外預設。

| 預設 | 說明 |
|---|---|
| 車後追蹤 | 預設跟隨，略低、可看到車尾燈與車牌 |
| 車後遠距 | 更高、更遠的跟隨 |
| 前 3/4 | 接近第二輪測試圖的右前方 3/4 |
| 側邊 | 右側正側面 |
| 俯瞰 | 高角度俯看 |

操作：

- C 或 👁 按鈕：循環切換。在車內按 C／👁 會先切到車外（保留目前預設），再按才循環
- 滑鼠拖曳或單指拖曳：在目前預設上水平環繞、俯仰（約 5°–85°）。只綁在 `#drivingCanvas` 上，點到 HUD 按鈕不會開始拖曳；畫布 `touch-action: none`，避免頁面捲動
- 滾輪或雙指縮放：距離限制約 4.5–24 m
- X 或 ↺ 重置視角：立刻回到**目前預設**的原始位置（不是一律回到車後追蹤）
- 放開拖曳約 4 秒後會平滑回正到目前預設
- 切換預設時相機會立刻定位，避免還停在上一個角度
- 車外時隱藏 HTML 方向盤，避免擋到車尾（手機版本來就沒有這個方向盤）
- 畫面上方會顯示目前視角名稱，例如「車外視角：前 3/4」

## 5. 測試結果

測試環境：box 上 Playwright + SwiftShader Chrome（`--use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader`），`python -m http.server` 提供檔案。這是軟體渲染，fps 絕對值偏低，只適合同環境前後比較，不能代表 Roger 的 Windows 實機。

### 5.1 正確性

- console／pageerror：沒有新的程式錯誤。只有與上一輪相同的 favicon `404`，以及 Tailwind CDN 的 production 警告
- 10 關都能開始、可以前進、可切換車內／車外。方向鍵駕駛沒有被拖曳視角干擾
- 方向燈：左／右，前 3/4 與車後 3/4 都拍了亮與滅；HUD 與車體同步。截圖見 `sig-*-on.webp`／`sig-*-off.webp`
- 視角：五種預設各一張（`view-*.webp`）。滑鼠拖曳後方位角約 −55°、俯仰 −9°；滾輪縮放距離 −1.2 m；按 X 後偏移歸零。C 連按五次會走完一輪預設（側邊 → 俯瞰 → 車後追蹤 → 車後遠距 → 前 3/4）。按鈕切換同樣有效
- 真實滑鼠拖曳／滾輪已驗證。觸控與滑鼠走同一套 Pointer Events；以程式合成的 PointerEvent 無法 `setPointerCapture`（瀏覽器限制），已加上 try／catch，避免丟錯。實機觸控需 Roger 在 Windows 上再確認

### 5.2 效能（SwiftShader，6 秒取樣）

| 條件 | 第二輪 `bf847f0` | 本輪 | 差異 |
|---|---|---|---|
| 啟動（按開始到初始化完成） | 4.72 s | 5.03 s | +0.31 s |
| L1 車內 fps／draw calls／三角形 | 3.27／190／68,100 | 3.28／190／68,100 | 幾乎不變 |
| L1 車外 fps／draw calls／三角形 | 2.86／211／72,776 | 3.27／213／73,166 | fps 持平或略好；calls +2（兩側方向燈 mesh） |
| L4 車內 fps／draw calls／三角形 | 3.06／182／67,604 | 3.39／182／67,604 | 幾乎不變 |

車外只多 2 個 draw call，沒有新增光源。SwiftShader 的 fps 有波動，重點是沒有明顯退步。

## 6. 前後對照截圖

截圖都在 `docs/visual4-img/`（webp）。

預設車外視角：

- 車後追蹤：`view-chase.webp`
- 車後遠距：`view-chaseFar.webp`
- 前 3/4：`view-front34.webp`
- 側邊：`view-side.webp`
- 俯瞰：`view-top.webp`
- 車內：`cockpit.webp`

方向燈（亮／滅）：`sig-left-front-on.webp`、`sig-left-front-off.webp`、`sig-right-front-on.webp`、`sig-right-front-off.webp`、`sig-left-rear-on.webp`、`sig-left-rear-off.webp`、`sig-right-rear-on.webp`、`sig-right-rear-off.webp`；車內 HUD：`sig-cockpit-left-on.webp`

拖曳視角：`orbit-before.webp`、`orbit-drag.webp`、`orbit-zoom.webp`、`orbit-reset.webp`（以及前 3/4 拖曳前後：`orbit-front34-before.webp`、`orbit-front34-after.webp`）

模型特寫：`ext-front34.webp`、`ext-side.webp`、`ext-rear34.webp`、`ext-front-detail.webp`、`ext-rear-detail.webp`

## 7. 已知限制

- 只在 SwiftShader 軟體渲染測過，實機 GPU 的樣貌、幀率、方向燈亮度請 Roger 在 Windows 上再開檔確認
- 車體仍是程序化幾何的風格化模型，不是掃描或官方 glTF，無法做到實車每一條腰線與漆面反射。前臉與頭燈的「神似」有限
- 車內 3D 儀表方向燈可能被 HTML 方向盤擋住；請以左下角 HUD 方向燈為準
- 沒有雙閃／警示燈（原本就沒有這個功能）
- 車牌文字仍用系統字型
- 底部 HUD 在部分車外角度仍會擋住畫面下方；車外已隱藏大型 HTML 方向盤
- 實車參考圖未放入 repo（授權見第 3 節）
