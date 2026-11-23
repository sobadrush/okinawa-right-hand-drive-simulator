# Okinawa 右駕模擬器：第二輪畫面優化（2026-11-22）

- 基準版本：GitHub main `fb903f4`（Roger-PC 工作樹，乾淨）
- 改前備份：`docs/backup/index.html.20261122`（與 `fb903f4` 的 `index.html` 逐位元組相同）
- 範圍：只改 3D 渲染。遊戲邏輯、關卡、計分、操控、碰撞與出界判定都不動

## 1. 目標

1. 玩家車改成紅色 Mazda CX-5 外觀的休旅車（車外視角），車內視角的引擎蓋、A 柱、儀表台也改成 CX-5 的比例與顏色
2. 環境挑 3～5 項 CP 值高、效能友善的項目
3. SwiftShader 軟體渲染下 fps 不比上一版掉超過 25%

## 2. 車體做法

- 全部程序化幾何（`ExtrudeGeometry` 側面輪廓＋細節件），不用外部 3D 模型或圖檔，不放 Mazda 商標（車頭用無字圓形標）
- 尺寸以實車約 4.55 m × 1.84 m × 1.68 m 為準，貼齊現有車位：原點在地面、車頭朝 local +Z，不動碰撞與攝影機邏輯
- 車漆：魂動紅 `#9b1b22` 金屬漆，`MeshPhysicalMaterial`（clearcoat）＋上一輪的 Canvas 漸層環境反射，在 SwiftShader 確認不會變黑
- 細節：五角水箱罩（黑網格＋細鉻邊）、細長 LED 頭燈＋C 形日行燈、L 形後燈、車頂架、側窗鉻飾條、後視鏡、黑色輪拱與下護板、多輻鋁圈、前後車牌
- 前輪跟著 `car.steering` 轉向、四輪依 `car.speed` 滾動（只讀取狀態，不寫回）

## 3. 環境項目（預計）

1. 路邊植栽：灌木叢與草叢用 `InstancedMesh`，棕櫚樹改成會下垂的葉片（樹幹加環節）
2. 沖繩街景：電線桿與電線、建築屋頂水塔與女兒牆、部分紅瓦屋頂
3. 遠景：霧中的山丘剪影帶（單一合併幾何）
4. 路面：柏油加輪跡與補修色塊，路緣加縫線
5. 光線：太陽色溫與天空微調（只動參數）

## 4. 效能策略

- 新增的重複物件一律用 `InstancedMesh` 或合併成單一幾何，盡量不增加 draw call
- 沿用 `GFX` 分級：觸控裝置減少植栽數量與幾何段數
- 不增加新光源，不加後處理

## 5. 驗收方式

- Playwright（Chromium＋SwiftShader）收集 console error 與 pageerror，必須為 0
- 10 關逐一進入，按方向鍵確認可以開動，切換車內／車外視角不報錯
- 截圖 1280×800、deviceScaleFactor 1.5：車內 2 張、車外 3 張（前 3/4、側面、後方）、環境 2～3 張，存 `docs/visual3-img/`（webp）
- 記錄改前改後 fps、draw call、三角形數

## 6. 實際改動

`index.html`：2,649 → 3,211 行（git diff：+726／−164）。只動渲染相關程式，`updateDrivingPhysics`、關卡、計分、出界判定、操控、攝影機位置都沒改。

### 6.1 玩家車：紅色 Mazda CX-5 風格休旅車

| 部位 | 做法 |
|---|---|
| 車身比例 | 長 4.57 m、寬 1.84 m、高約 1.67 m（含車頂架），軸距 2.70 m，輪徑 0.72 m；下車身與座艙各自用側面輪廓擠出，再依高度與前後位置向內收（肩線、車頭車尾收窄、座艙 tumblehome）。平滑法線保留稜線，大面上不會出現三角形斜紋 |
| 車漆 | 魂動紅 `#991a20`，`MeshPhysicalMaterial`（metalness 0.25、roughness 0.38、clearcoat 0.8）。沿用上一輪的 Canvas 漸層環境反射，SwiftShader 下沒有變黑 |
| 車頭 | 五角水箱罩（黑色菱形網格貼圖＋細鉻框）、中央無字圓形飾標（不放商標）、細長 LED 頭燈＋C 形日行燈、兩側導風口、銀色下護板＋黑色下緣（雙色保險桿） |
| 側面 | 黑色車窗、黑色 B 柱、窗框下緣鉻條、車門下緣鉻飾、門把、車身同色後照鏡、黑色輪拱飾板與輪拱內襯、黑色側裙 |
| 車尾 | 橫向細長後燈（含側面包覆與內圈亮環）、後擋、車頂尾翼、黑色後保險桿、銀色護板、雙出尾管 |
| 車頂 | 兩條縱向車頂架（含支腳） |
| 車輪 | 輪胎＋10 輻銀色鋁圈。前輪跟著 `car.steering` 轉向（最大 0.55 rad），四輪依實際移動距離滾動。只讀取車輛狀態，不寫回 |
| 車牌 | 前後各一面，Canvas 畫的白底綠字中性號碼「沖縄 300 わ 12-34」 |
| 車內視角 | 改成紅色長引擎蓋（含翼子板稜線）、深色儀表台、細 A 柱＋車門上緣。攝影機在車寬 0.6 m 處，所以 A 柱刻意往外放，落在畫面右側約 20～35°，不擋前方路口與號誌。HTML 方向盤與儀表沒有動 |

全部是程序化幾何，沒有任何外部模型、圖檔或字型。整台車約 21 個 draw call（舊的 R8 約 31 個）。

### 6.2 環境（5 項）

| 項目 | 做法 | Draw call |
|---|---|---|
| 1. 棕櫚樹 | 樹幹加環節與微彎，葉冠改成 9 片下垂的羽狀葉＋椰子（頂點色）。每棵大小、朝向、色調都不同。東西向道路也加了一排，共 54 棵 | 原本 200 個 mesh，現在是分區 InstancedMesh（十幾個） |
| 2. 路邊灌木 | 低多邊形灌木叢沿路邊與建築周圍擺放，約 12% 是九重葛、扶桑花色。桌機 240 叢、觸控裝置 140 叢；灌木不投影 | 分區 InstancedMesh |
| 3. 電線桿與電線 | 水泥桿＋橫擔＋礙子＋變壓器，共 21 支；每兩支之間拉 3 條下垂電線，全部合成一個 LineSegments | 分區 InstancedMesh＋1 |
| 4. 沖繩屋頂 | 部分 2 層樓改成紅瓦四坡屋頂（Canvas 畫的赤瓦＋白色灰泥縫），其餘平頂加水塔 | 2 |
| 5. 遠景與天空 | 東、南、北三面兩層丘陵剪影（西側是海所以不放），用霧自然淡出；雲從 15 個 mesh 合併成 1 個，數量從 5 朵增加到 9 朵 | 2 |

第 3 節計畫裡的「路面」與「太陽色溫」兩項這次沒做：效能預算優先給植栽和街景，光線也沿用上一輪的參數。

InstancedMesh 依道路方向與距離分塊，每塊各自算包圍球，攝影機和陰影相機都能整塊剔除看不到的區塊（r128 的 InstancedMesh 不會自動算全部 instance 的範圍）。

### 6.3 前後對照

車外前 3/4（左：`fb903f4`，右：本次）：

![車外前 3/4](visual3-img/compare-ext-front34.webp)

車外側面：

![車外側面](visual3-img/compare-ext-side.webp)

車內第一人稱：

![車內視角](visual3-img/compare-cockpit-L1.webp)

車外追蹤視角：

![追蹤視角](visual3-img/compare-chase-L1.webp)

街景（電線桿、灌木、紅瓦屋頂、遠山）：

![街景](visual3-img/compare-env-street.webp)

![俯瞰](visual3-img/compare-env-wide.webp)

所有單張截圖都放在 `visual3-img/`（`before-*` 是 `fb903f4`，`after-*` 是本次；1280×800、deviceScaleFactor 1.5）：

| 類別 | 檔案 |
|---|---|
| 車內 | `after-cockpit-L1`、`after-cockpit-L2-intersection`、`after-cockpit-L4-signal` |
| 車外 | `after-ext-front34`（前 3/4，前輪右轉）、`after-ext-side`、`after-ext-rear34`、`after-ext-front-detail`、`after-chase-L1`、`after-ext-driving-turn`（實際開動中左轉） |
| 環境 | `after-env-street`、`after-env-wide`、`after-env-hills` |
| README 用 PNG | `readme-cx5-front34.png`、`readme-cockpit.png` |

## 7. 驗收結果

環境：box 上的 Playwright＋Chrome（SwiftShader 軟體渲染），本機 `http.server`。

| 項目 | 結果 |
|---|---|
| JavaScript 錯誤（pageerror、console error） | 0。console 只有本機伺服器沒有 `/favicon.ico` 的 404（伺服器日誌確認只有這個路徑），以及 Tailwind CDN 的 production 警告，改前也一樣 |
| 10 關 | 全部能從選單進入，`isDriving = true`，按住 ↑ 2.5 秒可以前進（車速 0.125～0.154），每關都切換車內／車外視角，不報錯 |
| 觸控裝置（390×844、iPhone UA） | `GFX_IS_TOUCH = true`，降級路徑可以正常載入、切換視角，0 錯誤 |
| three.js CDN | box 可以連到 cdnjs r128（HTTP 200） |

效能（桌機 1280×800、pixelRatio 1、SwiftShader；每段量 6 秒，改前改後交替跑 3 輪取平均）：

| 場景 | 改前 fps | 改後 fps | 變化 | Draw calls（前 → 後） | 三角形（前 → 後） |
|---|---|---|---|---|---|
| 第 1 關車內 | 3.65 | 3.20 | −12% | 252 → 190 | 15k → 68k |
| 第 1 關車外 | 3.27 | 2.90 | −11% | 280 → 211 | 15k → 73k |
| 第 4 關車內 | 3.49 | 3.16 | −9% | 244 → 182 | 15k → 68k |
| 啟動到可開車 | 約 3.9 s | 約 5.1 s | +1.2 s | — | — |

都在「不比上一版掉超過 25%」以內。三角形變多主要來自植栽與電線桿，對實體 GPU 是很輕的量；draw call 反而少了約 25%。

## 8. 已知限制

- **只在 Chromium＋SwiftShader 測過**。實機 GPU 的 fps、clearcoat 車漆反光、陰影要請 Roger 在 Mac／手機上看一次。
- **車內視角的攝影機沒有動**（車寬 0.6 m、高 1.35 m）。這個位置比真實駕駛座更靠外，所以車內的 A 柱是「看起來合理」的位置，不是和車外模型逐點對齊。
- 車外視角下，HTML 方向盤疊在畫面下方，會遮住車尾一部分。這是既有 UI，這次沒動。
- 造型是「CX-5 風格」的低多邊形近似，不是精確的原廠外型；沒有放 Mazda 商標，車頭用無字圓形飾標。
- 車牌文字用系統字型（Canvas），不同作業系統的字形會略有差異。
- 車輪滾動是用每幀位移推算的，重新開始關卡、瞬移時會略過一幀，不影響操控。
- 截圖取景用 `__simDebug` 設定車輛座標，以及暫時包一層 `update3DCamera` 覆寫攝影機（只在測試腳本裡，不在 `index.html`）。
- 啟動時間多了約 1.2 秒（SwiftShader 下編譯新材質、產生幾何），實機應該會更短。
