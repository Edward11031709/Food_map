# 捷運站周邊店家覆蓋規劃

## 目標與範圍

- 目標：每個營運中的大台北捷運站建立 100 家附近店家的候選關聯。
- 站點清單採臺北市政府交通局公布的全網絡版本，包含六條路線及環狀線一期。交通局 2026-09-19 更新的官方 FAQ 列出全網絡 **132 站**，且於 2026-11-09 複核：[交通局官方說明](https://english.dorts.gov.taipei/News_Content.aspx?n=AB4A7B7BEC662D44&s=CC75FA615F8BE89C&sms=5B794C46F3CDE718)。本專案以 132 站作規劃基準，若官方日後更新，需重新核對。
- 臺北市資料大平臺的「臺北捷運車站資料服務」CSV 由捷運公司提供，2026-09-04 更新，含 StationID、StationName、StationPosition、StationAddress 等欄位：[官方車站資料集](https://data.taipei/dataset/detail?id=1eefa68d-7c8d-491b-8e75-66a161947426)。
- 同平台「臺北捷運路線車站資料服務」CSV 亦於 2026-09-04 更新，含 LineID 及 Stations 等欄位，可用於補齊路線關係：[官方路線車站資料集](https://data.taipei/dataset/detail?id=8bf00fa8-86a5-437e-b5c7-9bc0fe0e2971)。
- 臺北市政府的「設址臺北市所營事業含餐館業清冊」CSV 更新於 2026-07-30，包含統一編號、商業名稱、地址及經緯度；提供機關提醒登記 F501060 不代表現場確實營業，必須另行查證：[資料集](https://data.taipei/dataset/detail?id=178abc4e-fe32-4fc9-af3a-7baf1c15082c)。
- 初始附近範圍：車站周邊 800 公尺。若候選不足 100 家，擴大範圍前需記錄實際半徑及原因；不以重複店家或無來源紀錄填滿。
- 100 是每站店家關聯目標，不是每站都新建 100 份不同店家主檔。同一家店可同時關聯多站，`places` 只保留一份。

## 資料表

- `mrt_stations`: 官方車站代碼、站名、路線、行政區、座標、來源、啟用狀態與 `target_place_count=100`。
- `place_mrt_stations`: 店家與站點多對多關聯，分開保存直線距離、步行距離、步行分鐘數、關聯方式和查證狀態。
- `places`: 店家主檔；`sources` / `place_sources`: 各欄位來源與關聯。

## 查證標準

| 狀態 | 意義 | 使用方式 |
|---|---|---|
| `verified` | 店名、分店地址、目前營運狀態及必要店家資訊已完成交叉查證 | 官方現行資料與可接受的第二來源互相吻合 |
| `partially_verified` | 至少有可靠來源能確認店名／分店位置，但營業狀態、時段或其他資料仍未完整核實 | 官方商場名錄或官方交通／商場資料能識別店名與樓層 |
| `needs_review` | 只有第三方搜尋結果、來源不一致、可能歇業或分店資訊不完整 | 留給人工核對，不可當成已確認 |
| `unverified` | 尚未取得足夠來源 | 不可標成 verified |

**重要：** 政府商業登記只證明資料登記存在，不直接證明現場仍營業。臺北市「設址臺北市所營事業含餐館業清冊」的提供機關備註亦明確指出，登記餐館業項目是否實際營業須以現場為準。不得為達成每站 100 家的數量而把未確認店家改標為已查證。

## 來源優先順序

1. 臺北市政府／新北市政府開放資料、捷運公司站點資料及官方商場名錄。
2. 店家官方網站、官方 LINE／社群及店家現行分店頁。
3. Google Maps 店家頁、地圖搜尋結果，可用於導航與交叉查證。
4. Michelin Guide、可信餐飲名錄等第三方資料，用於補充，不可取代官方營業資訊。

網站詳情頁會提供 Google Maps 搜尋連結（店名＋地址），並在已知時提供官方網站。Google Maps 搜尋 URL 是方便使用者定位與人工核對的入口，不代表資料已驗證或提供精確座標。

## 第一批進度（2026-11-16）

| 車站 | 店家關聯數 | 目標 | 狀態 |
|---|---:|---:|---|
| 台北101／世貿站（R03） | 58 | 100 | 進行中 |

目前 58 家：52 家部分查證、6 家待確認、0 家完全查證。前 52 家來自台北101官方店家／美食名錄，僅將可由官方名錄支持的店名與樓層列為部分查證；另 6 家來自信義商圈 Google Maps 候選搜尋，來源能提供店名與地址，但是否落在 800 公尺搜尋半徑及目前營業狀態仍待確認，故標為 needs_review。所有店家未核實的營業時段、價格及精確座標留空；沒有座標的店家不會出現在地圖 marker 上。

目前資料庫只建立台北101／世貿站（R03）這 1 個站點主檔；其餘 131 站尚待依官方最新站碼清單匯入。132 站 × 每站 100 家是約 13,200 筆站點—店家關聯目標，不代表要建立 13,200 家互不重複的店家。


## 第二批擴充（2026-11-17）

| 車站 | 店家關聯數 | 目標 | 本輪新增 | 查證摘要 |
|---|---:|---:|---:|---|
| 台北101／世貿站（R03） | 79 | 100 | 21 | 58 家部分查證、21 家待確認、0 家完全查證 |

本輪新增 21 筆店家主檔及 21 筆 R03 關聯，並新增 29 筆店家—來源關聯。4 家來自台北101官方近期美食專題：Läderach 台北101旗艦店、饗壹鍋台北101店、養心茶樓 mini 台北101店、五燈獎豬腳飯台北101店。另補充 17 間信義區早餐、便當、乾麵、牛肉麵、豆漿、水煎包、麵線、豆花及甜點候選：家香豆漿店、詹字號麵食館、開囍滷肉專賣店、藤香厚工豆花、加油添醋烏醋乾麵、黃金麵線、徐記古早味水煎包、潮饌麵府、上悅龍記燒臘、包果 Baoguo、老北一菜盒店、Jane味碳烤三明治、阿珍大腸麵線、古早味雞蛋糕、穆記牛肉麵、七飯 SEVEN RICE、宜品乾拌麵。

本輪新增 21 筆中，6 筆列為 partially_verified（4 筆官方商場名錄，另含米其林指南支持的開囍與商家名錄／外送頁支持的上悅龍記）；15 筆列為 needs_review，因為來源多為地圖候選或第三方目錄，仍需現場／官方核對營業狀態與細節。店家主檔新增數 21，疑似重複略過數 0；既有 Master Jun Beef Noodles 台北101店沒有重複建立，而是補入「竣師傅」別名及官方新進品牌來源。

**半徑限制：** 17 間街邊店是信義區／吳興街、莊敬路一帶候選名單；目前尚未全部完成距離量測及步行路徑核查，因此關聯的直線距離、步行距離與步行分鐘數均保留 null，且關聯狀態為 needs_review。不能將所有店家宣稱為已確認位於 R03 站 800 公尺內。官方商場店家則以台北101名錄作為館內位置依據。

本輪未填入未核實的價格、營業時段、菜單售價或精確座標。新增店家若 last_verified_at 為 null，網站顯示「尚無確認紀錄」；只有當本輪來源支持明確欄位時才填入日期，不會把資料輸入日期當成完整營業查證日期。

主要來源：
- [台北101官方新進美食專題](https://stage.taipei101mall.com.tw/article/1150)
- [Läderach Taiwan 官方網站／門市資訊](https://tw.laderach.com/)
- [米其林指南：開囍](https://guide.michelin.com/tw/zh_TW/taipei-region/taipei/restaurant/open-smile)
- [上悅龍記燒臘商家名錄](https://bizlion.com.tw/bizlion/Store/Detail?storeId=9296) 及 [Uber Eats 店家頁](https://www.ubereats.com/tw/store/%E4%B8%8A%E6%82%85%E9%BE%8D%E8%A8%98%E7%87%92%E8%87%98-%E5%8F%B0%E5%8C%97%E4%B8%96%E8%B2%BF%E5%BA%97/CxtTUpGdSn-x_acqi5D_oQ)
- [iFoodie 世貿101小吃名單](https://ifoodie.tw/explore/%E5%8F%B0%E5%8C%97%E5%B8%82/list/%E4%B8%96%E8%B2%BF101%E5%B0%8F%E5%90%83)
- 其餘街邊候選均在 Supabase sources 留存各店的 Google Maps 搜尋連結，僅作候選定位與人工核對入口，不視為精確座標或營業狀態證明。

截至本輪結束，R03 尚有 21 筆關聯未達 100 家目標；但是否符合 800 公尺範圍與資料查證品質仍須另行核對，不能僅按筆數視為完成。


## 第三批補查與擴充（2026-11-17）

| 車站 | 店家關聯數 | 目標 | 本輪新增 | 重新查核 | 本輪狀態 |
|---|---:|---:|---:|---:|---|
| 台北101／世貿站（R03） | 80 | 100 | 1 | 3 | 61 家部分查證、19 家待確認、0 家完全查證 |

本輪新增 1 家「秦小姐豆漿 信義店」，建立 1 筆 places 主檔、1 筆 R03 關聯及 2 筆來源關聯。地址與電話由 Uber Eats 店家頁及 WANT EAT FOOD 2026-08-23 資料交叉支持；列為 partially_verified，因目前仍未取得店家官方現行營業公告，營業時間與價格保留未知。R03 關聯維持 needs_review，未量測可追溯距離，不能宣稱符合 800 公尺範圍。

重新查核 3 家既有店家：家香豆漿店（OpenRice 當日可讀資料及 2026-04-07 更新文章）、藤香厚工豆花（臺北市友善店家資料及臺北市商業處資料）、開囍滷肉專賣店（米其林指南及 2026-10-01 近期店家資料）。本輪只更新查核日期及來源關聯，不把第三方舊菜單或價格當成現行價格，也未批次覆寫營業時間。

藤香厚工豆花的臺北市友善店家資料明確列出地址、電話、營業時間、Facebook 連結及座標（25.0334168, 121.5590325），並有臺北市商業處資料交叉支持品牌與地址；因此補入可追溯座標及座標來源，地圖可依此建立 marker。此座標不是推測或由商場地址轉換而來。

另查到「早點，見面」的愛食記搜尋結果有已歇業版本，與仍顯示營業的舊索引頁存在衝突，因此本輪**沒有新增**該店，保留人工確認，不把舊名錄當成仍營業證據。

本輪新增數 1、重複略過數 0、重新查核數 3、店家重要資訊有變動數 1（藤香厚工豆花補入有來源的座標與官方社群連結）、待人工確認數 1（秦小姐豆漿的 R03 距離／營業狀態仍待確認；既有 needs_review 紀錄亦持續保留）。R03 目前 80/100，尚差 20 筆關聯；其中部分關聯距離尚未確認，不能以筆數代表 800 公尺範圍已完成。

主要來源：
- [臺北市友善店家：藤香厚工豆花](https://friendlystore.taipei/store/tw/pg1/3/company/7467)
- [臺北市商業處：藤香厚工豆花](https://www.tcooc.gov.taipei/cp.aspx?n=8D0974959002A45D&s=D9B4B5182196CDA3)
- [OpenRice：家香豆漿店](https://tw.openrice.com/zh/taipei/r-%E5%AE%B6%E9%A6%99%E8%B1%86%E6%BC%BF%E5%BA%97-%E4%BF%A1%E7%BE%A9%E5%8D%80-%E5%8F%B0%E7%81%A3%E8%8F%9C-%E6%B2%99%E5%BE%8B-r525743)
- [Achu：家香豆漿店（2026-04-07）](https://achu.tw/jia-xiang-wuxing/)
- [米其林指南：開囍](https://guide.michelin.com/tw/zh_TW/taipei-region/taipei/restaurant/open-smile)
- [WANT EAT FOOD：秦小眷豆漿信義店（2026-08-23）](https://wanteatfood.com/98736)
- [Uber Eats：秦小姐豆漿信義店](https://www.ubereats.com/tw/store/%E7%A7%A6%E5%B0%8F%E5%A7%90%E8%B1%86%E6%BC%BF-%E4%BF%A1%E7%BE%A9%E5%BA%97/0ottRnXpXC-M-jcTZLpWeQ)
- [愛食記：早點，見面（資料頁出現已歇業版本）](https://www.ifoodie.tw/restaurant/65f6e9c57be9c325e9c257d0-%E6%97%A9%E9%BB%9E-%E8%A6%8B%E9%9D%A2-%E6%97%A9%E9%A4%90%E5%BA%97-%E5%B7%B2%E6%AD%87%E6%A5%AD-)

last_verified_at 僅對本輪實際重新核對的既有店家更新；新增店家日期表示本輪來源查核日期，不代表完整營業狀態已確認。網站卡片與詳情仍直接使用 last_verified_at；null 仍顯示「尚無確認紀錄」。本輪未新增 migration，未修改 schema 或 RLS。


## 第四批每週維護（2026-11-23）

| 車站 | 候選關聯數 | 目標 | 本輪新增 | 重新查核 | 店家主檔狀態 | 關聯狀態 |
|---|---:|---:|---:|---:|---|---|
| 台北101／世貿站（R03） | 83 | 100 | 3 | 4 | 68 部分查證、15 待確認 | 56 部分查證、27 待確認、0 完全查證 |

本輪新增 3 家，均先比對既有名稱、別名及地址，未發現重複：
- **陳記米糕**：臺北市信義區吳興街150號，02-2737-3426。以 Uber Eats、WANT EAT FOOD（2026-03-15）及 WalkerLand（2026-02-25）交叉支持店名、地址、電話及品項，列為 partially_verified。
- **查記麵館**：臺北市信義區吳興街37號1樓，02-2758-8538。以 FindGlocal 店家資訊、WalkerLand（2026-04-09）及 PEKO（2025-12-19）交叉支持店名、地址、電話及麵食資訊，列為 partially_verified。
- **世貿好吃炸蛋餅**：臺北市信義區吳興街106巷11號，0936-723-238。以愛食記（含 2026-11-01 食記）及 WalkerLand（2026-04-09）支持店名、地址、電話及早餐類型，列為 partially_verified。

以上三家均未寫入價格、營業時間、精確座標或未經證實的飲食需求。來源提及的菜單與營業時間可能變動，未將舊文章數字當成目前值。

重新查核 4 家既有店家：
- **七飯 SEVEN RICE 世貿店**：重新核對分店地址、電話及近期店家公告，補入頁面所連結的 LINE 聯絡入口；狀態由 needs_review 調整為 partially_verified。
- **徐記古早味水煎包－吳興店**：重新核對 Uber Eats 現行店家頁、地址及近期評價；狀態調整為 partially_verified。電話仍為 null。
- **加油添醋烏醋乾麵**：以 2026-06-25 店家介紹及 Uber Eats 頁核對名稱、地址、電話與品項；狀態調整為 partially_verified。但來源明確描述從 R03 步行約 15 分鐘，因此其 R03 關聯仍標 needs_review，不視為 800 公尺內已確認店家。
- **黃金麵線（吳興街）**：以 TVBS 食尚玩家店家頁及 Uber Eats 頁核對名稱、地址、電話。不同來源的營業時段略有差異，故不更新營業時間；狀態調整為 partially_verified。

**距離與 800 公尺限制：** 本輪沒有新增任何座標，也沒有寫入直線距離或步行距離。WANT EAT FOOD 對陳記米糕刊載「500 公尺／步行 7 分鐘」，PEKO 對查記麵館刊載步行約 5 分鐘；這些是第三方文字敘述，並非可追溯的實際路徑或官方測量，因此只保留來源，不將數字寫入距離欄位，兩家 R03 關聯均維持 needs_review。世貿好吃炸蛋餅也尚無可追溯距離，關聯維持 needs_review。另有來源指出邱記涼麵距 R03 約 850 公尺／步行 12 分鐘，超過初始 800 公尺範圍，本輪不新增其 R03 關聯；281 雞蛋糕亦因無法確認在 800 公尺範圍內而未新增。

截至本輪結束，R03 有 83 筆候選店家關聯，尚差 17 筆達到名目 100 家目標；但**0 筆關聯具有可追溯的直線或步行距離，0 筆可據此宣稱已完成 800 公尺範圍查證**。R03 車站主檔的 latitude／longitude 仍為 null；資料庫目前只有 R03 一筆車站主檔，依官方文件規劃的其餘 131 站尚未匯入。不可把 83 筆候選關聯當成 83 家都在 800 公尺內。

本輪統計：新增 3、重複略過 0、重新查核 4、既有店家重要聯絡資訊變動 1（七飯補入 LINE 入口）、查證狀態更新 4、待人工確認 27 筆站點關聯及 15 家店家主檔。另有 9 家已發布店家的 last_verified_at 仍為 null，網站應顯示「尚無確認紀錄」。

最後確認日期呈現已檢查：index.html 卡片及詳情直接使用 places.last_verified_at，null 顯示「尚無確認紀錄」；查證狀態以 verification_status 顯示；日期以 Asia/Taipei 格式化。沒有以 created_at／updated_at 代替查證日期。本輪沒有修改 index.html，因此沒有宣稱完成新的前端互動測試。

主要來源：
- [陳記米糕－Uber Eats](https://www.ubereats.com/tw/store/%E9%99%B3%E8%A8%98%E7%B1%B3%E7%B3%95/GKXlwR6eTYexXxIF9zB2xw)
- [陳記米糕－WANT EAT FOOD（2026-03-15）](https://wanteatfood.com/18838)
- [陳記米糕－WalkerLand（2026-02-25）](https://www.walkerland.com.tw/article/view/421965)
- [查記麵館－FindGlocal 店家資訊](https://www.findglocal.com/TW/Taipei/348780175564083/%E6%9F%A5%E8%A8%98%E9%BA%B5%E9%A4%A8%E7%B2%89%E7%B5%B2%E5%9C%98)
- [查記麵館－PEKO（2025-12-19）](https://pekoblog.tw/chachi/)
- [世貿好吃炸蛋餅－愛食記](https://www.ifoodie.tw/restaurant/6ae73bfe88a06b1c26416db6-%E4%B8%96%E8%B2%BF%E5%A5%BD%E5%90%83%E7%82%B8%E8%9B%8B%E9%A4%85)
- [吳興街銅板美食－WalkerLand（2026-04-09）](https://www.walkerland.com.tw/subject/view/422682)
- [徐記古早味水煎包－Uber Eats](https://www.ubereats.com/tw/store/%E5%BE%90%E8%A8%98-%E5%8F%A4%E6%97%A9%E5%91%B3%E6%B0%B4%E7%85%8E%E5%8C%85-%E5%90%B3%E8%88%88%E5%BA%97/Sz_DA08iVpWtTUrtgPsKow)
- [七飯 SEVEN RICE－FoodYas 店家資訊與公告](https://www.foodyas.com/TW/Taipei/103276025726483/%E4%B8%83%E9%A3%AF--SEVEN-RICE---%E5%A5%BD%E5%90%83%E5%81%A5%E5%BA%B7%E9%A4%90%E7%9B%92)
- [加油添醋－2026-06-25 店家介紹](https://litwenblog.com/jiayoutiancu/)
- [加油添醋－Uber Eats](https://www.ubereats.com/tw/store/%E5%8A%A0%E6%B2%B9%E6%B7%BB%E9%86%8B%E9%BA%B5%E5%BA%97/lMJvHpXgSBGtSES30YEqFg)
- [黃金麵線－TVBS 食尚玩家](https://supertaste.tvbs.com.tw/infocard/26937)
- [黃金麵線－Uber Eats](https://www.ubereats.com/tw/store/%E4%BF%A1%E7%BE%A9%E9%BB%83%E9%87%91%E9%BA%B5%E7%B7%9A-%E5%90%B3%E8%88%88%E8%A1%97/RWWGSAEaQuSe3LyapW2AaA)
- [邱記涼麵－WANT EAT FOOD（2026-06-18；刊載 850 公尺）](https://wanteatfood.com/28271)

本輪未新增 migration、未修改 schema 或 RLS。資料表 RLS 仍全部啟用；公開角色無店家／來源／捷運資料寫入權限，authenticated 的 INSERT／DELETE 僅限本人 favorites 與 place_visits。Supabase 遠端 migration history 與 Repo 內 6 筆 migration 版本一致。


## 第五輪每週維護（2026-11-30）

| 車站 | 最近一次有資料庫證據的候選關聯數 | 目標 | 本輪新增 | 本輪重新查核 | 本輪資訊變動 |
|---|---:|---:|---:|---:|---:|
| 台北101／世貿站（R03） | 83（截至 2026-11-23） | 100 | 0 | 0 | 0 |

**重要限制：本輪 Supabase 專案無法連線。** 2026-11-30 09:24（Asia/Taipei）透過 Primary 連線讀取 Food_map 專案 metadata，回報狀態為 `INACTIVE`。隨後 `list_migrations` 連續逾時，資料庫工具亦回報資料庫目前不可存取。因此本輪無法讀取遠端 schema、migration history、RLS／GRANT 或現有店家資料，也不能執行名稱／分店／地址／電話／網址去重、店家重查或任何資料寫入。沒有嘗試重啟專案，以避免在未確認費用及運作影響前改變專案運行狀態。

本輪新增 0 家、重複略過 0 家（本輪未寫入資料；因無法讀取資料庫，不能聲稱已完成重複比對）、重新查核 0 家、重要資訊變動 0 家。這不是資料沒有變動的結論，而是無法取得足夠資料庫證據。本輪待人工／管理操作事項為恢復 Supabase 專案可用狀態，之後重新比對店家主檔與多對多關聯，再繼續批次工作。

**覆蓋數僅列最後一次已記錄快照，不代表本輪已重新確認：** R03 為 83/100；2026-11-23 文件紀錄為店家主檔 68 家 partially_verified、15 家 needs_review，站點關聯 56 筆 partially_verified、27 筆 needs_review、0 筆 verified。當時沒有任何站點—店家關聯具有可追溯的直線或步行距離，因此不能宣稱已確認符合 800 公尺範圍。其餘 131 個官方站點主檔當時尚未匯入。上述數字本輪均未能向 Supabase 重新核對。

本輪公開來源檢查：
- [台北101官方美食搜尋目錄](https://www.taipei-101.com.tw/tw/food/foodsearch)：頁面可讀取，列有餐飲類別、餐期／飲食篩選及樓層導覽；目前可讀取的頁面文字未展開具體店家清單，因此沒有據此認定新店家或營業變動。
- [台北101官方首頁](https://www.taipei-101.com.tw/tw)：可見 2026 年底活動公告及官方最新消息，但沒有可對應到現有店家主檔的具體歇業／搬遷證據。
- [臺北捷運公司 R03 台北101／世貿站官方頁](https://web.metro.taipei/pages2026/WebStation/100/7)：確認官方站名及 R03 站碼；位置圖頁可查看站體位置，但目前可讀取文字沒有提供可直接匯入的 WGS84 座標。
- [臺北市資料大平臺：臺北捷運車站資料服務](https://data.taipei/dataset/detail?id=1eefa68d-7c8d-491b-8e75-66a161947426)：官方資料集 CSV 元資料顯示 2026-09-04 更新，欄位包含 StationID、StationName、StationPosition、StationAddress；可作恢復連線後匯入 132 站站碼與座標的優先來源。本輪未下載／匯入資料，也未推測 R03 座標。

Repo 端檢查：根目錄 `AGENTS.md`、`README.md`、`docs/mrt-coverage.md`、`docs/data-dictionary.md`、`docs/design-system.md`、`docs/map.md`、`index.html` 均已讀取。Repo 內目前有 6 個 migration SQL 檔；由於遠端專案 INACTIVE，本輪不能宣稱遠端 migration history 與 Repo 一致。已檢視 Repo migrations 的 RLS／GRANT 宣告：核心公開店家資料採 SELECT 權限；`ingestion_runs` 撤銷公開權限；捷運資料採公開 SELECT；會員 profiles、user_roles、favorites、place_visits 採本人範圍政策；公開社群彙總只開放 SELECT。這是 Repo 靜態檢視，不代表遠端實際權限已重新驗證。

網站靜態檢查：`index.html` 店家卡片及詳情均讀取 `last_verified_at`，並獨立呈現 `verification_status`；null 日期顯示「尚無確認紀錄」。地圖仍只對有有效座標的店家建立 marker，保留 OpenStreetMap attribution 與無座標空狀態；手機版 CSS breakpoint 存在。本輪未修改網站，因此未宣稱完成互動回歸測試或部署驗證。

本輪未新增 migration、未修改 schema／RLS／GRANT、未寫入 places 或 place_mrt_stations。恢復專案後優先：1. 重新讀取遠端 migrations、schema、RLS／GRANT；2. 重新統計所有站點與 R03 關聯，確認 last_verified_at 為 null 的店家；3. 匯入並核對官方 132 站資料（以當時最新官方清單為準）；4. 先用官方站點與有來源的店家座標計算可追溯直線距離，沒有可靠步行路徑仍保留 null；5. 再進行 10–20 家小批次新增／查核。

已完成 AGENTS.md 第 14 節自我檢查，本輪沒有新增長期規則或程式架構變更，無需修訂 AGENTS.md。此輪執行紀錄保留於本文件；遠端資料庫恢復後須重新核實上述歷史快照，不能直接沿用為現況。


## 第六輪每週維護（2026-12-07）

| 車站 | 最近可核實候選關聯 | 目標 | 本輪新增 | 重複略過 | 重新查核 | 資訊變動 |
|---|---:|---:|---:|---:|---:|---:|
| 台北101／世貿站（R03） | 83（最後成功讀取快照 2026-11-23） | 100 | 0 | 0（無法做 DB 去重） | 0 | 0 |

**阻斷狀態再次確認：** 2026-12-07 09:35（Asia/Taipei）透過 Supabase Primary 連線執行 project listing 與 get_project，兩者均回報 Food_map（ref `ummatvzyffqjhdhpnuar`）狀態為 `INACTIVE`。本輪未嘗試 restore／resume，因恢復運算可能涉及計費或運作狀態變更，不能在未確認成本與授權下擅自啟動。未對資料庫執行任何寫入。

本輪新增 0、重複略過 0（並非確認無重複，而是無法讀取主檔）、重新查核 0、重要資訊變動 0。資料庫本身及目前店家清單不可讀，因此無法核對名稱、分店、地址、電話、官網或來源關聯；也無法確認目前 published 數量、last_verified_at 空值數、schema、遠端 migrations、RLS／GRANT。不得將 11/23 快照視為本輪現況。

Repo 靜態檢查：已讀 AGENTS.md、README.md、docs/mrt-coverage.md、docs/data-dictionary.md、docs/design-system.md、docs/map.md、index.html，並列出 migrations 目錄。Repo 目前有 6 個 migration SQL 檔（最新為 20261116161702_use_public_community_counts_projection.sql）；遠端是否仍與 Repo 相同，因專案 INACTIVE 無法證實。index.html 保留 last_verified_at 直接顯示、null 顯示「尚無確認紀錄」、verification_status 分開呈現、只對有效座標建立 marker、OSM attribution 及無座標空狀態。網站本輪未修改，未宣稱互動回歸測試或部署成功。

覆蓋進度僅能引用最後成功資料快照：R03 83/100 候選關聯；當時店家主檔 68 partially_verified、15 needs_review，關聯 56 partially_verified、27 needs_review、0 verified；0 筆關聯具可追溯直線／步行距離，不能認定完成初始 800m。官方其餘 131 站當時尚未匯入。這些數字均待 Supabase 恢復後重讀。

主要官方參考仍可用於恢復後工作：
- [臺北捷運公司 R03 官方站頁](https://web.metro.taipei/pages2026/WebStation/100/7)
- [臺北市資料大平臺捷運車站資料集（2026-09-04 metadata）](https://data.taipei/dataset/detail?id=1eefa68d-7c8d-491b-8e75-66a161947426)
- [台北101官方美食目錄](https://www.taipei-101.com.tw/tw/food/foodsearch)

恢復後依序執行：先核對遠端 migration/schema/RLS/GRANT，再全表讀取 places、sources、place_sources、mrt_stations、place_mrt_stations；確認最新站點清單及重複，再處理 10–20 筆新增／查核小批次。未確認距離的候選關聯不應當成 800m 合格數。

已完成 AGENTS.md 第 14 節自我檢查：無新增永久規則，無需修改 AGENTS.md。本輪記錄已更新；無 migration、schema、RLS、GRANT 或店家資料寫入。


## 第七輪每週維護（2026-12-14）

| 車站 | 最近可核實候選關聯 | 目標 | 本輪新增 | 重複略過 | 重新查核 | 資訊變動 |
|---|---:|---:|---:|---:|---:|---:|
| 台北101／世貿站（R03） | 83（最後成功讀取快照 2026-11-23） | 100 | 0 | 0（無法執行 DB 去重） | 0 | 0 |

**Supabase 可用性再次確認：** 2026-12-14 09:04（Asia/Taipei）透過既有 Primary 連線讀取 project metadata，Food_map（ref `ummatvzyffqjhdhpnuar`）仍回報 `INACTIVE`。本輪 `list_migrations` 因 connection timeout 失敗，唯讀 SQL 回報資料庫目前不可存取。沒有 restore／resume，也沒有任何 DB 寫入；不在未確認費用與授權下啟動運算。

本輪新增 0、重複略過 0（無法讀取主檔，不代表已確認無重複）、重新查核 0、重要資訊變動 0。遠端店家主檔、sources、place_sources、站點與關聯表、schema、migration history、RLS／GRANT、published 數量及 last_verified_at 空值數均無法重新核對。11/23 的 R03 83 筆僅為歷史快照，不能當成本輪現況。

**本輪公開來源候選發現（只建待比對清單，不計入 places 或站點覆蓋）：**
- [TAIPEI 101 官方樓層資訊](https://www.taipei-101.com.tw/tw/explore/floor)：官方說明 B1–6F 為購物／美食區，85–86F 為 Sky Dining，88–101F 為觀景及相關設施；此頁未列完整租戶清單，不能單獨證明個別餐廳現況。
- [台北101購物中心餐廳專題](https://stage.taipei101mall.com.tw/article/394)：列出饗 A JOY、興波咖啡、Diamond Tony's、鼎泰豐、捌伍添第、食令 SHABU、Salt & Stone、富錦樹、初魚鮨等候比對候選；文章含價格／餐廳描述，需再以官方品牌或官方商場店家頁核實，不可直接匯入。
- [FETnet 2026-11-24 台北101餐廳整理](https://www.fetnet.net/content/cbu/tw/lifecircle/life/2026/11/101Resrunt.html)：列出 B1、4F、5F、35F、85F、86F、88F 候選品牌，包括 Bacha Coffee、CAFE ACME、菜鳥書蒔 35 VEGEtable、天空興波及 kafeD 等。此為第三方近期文章，僅供恢復 DB 後與既有名稱／分店／地址比對，不視為營業狀態的充分證據。
- [ELLE 2026-11-21 台北101美食整理](https://www.elle.com/tw/life/foodie/g60751212/taipei-101-restaurant-recommend/)：可補充 Bacha Coffee 等近期候選，但仍須以官方來源交叉核對。
- [臺北市資料大平臺：捷運路線車站資料服務](https://data.taipei/dataset/detail?id=8bf00fa8-86a5-437e-b5c7-9bc0fe0e2971)：metadata 顯示 2026-09-04 更新，含 SEQNO、LineID、Stations、UpdateTime、Valid Time；與先前「捷運車站資料服務」資料集欄位不同。恢復後應先確認實際 CSV schema，再選擇合適官方站點來源，不要假定兩份資料欄位相同。

Repo 靜態檢查：本輪重新讀取 AGENTS.md、README.md、docs/mrt-coverage.md、docs/data-dictionary.md、docs/design-system.md、docs/map.md 及 index.html。index.html 確認卡片使用 `last_verified_at`，null 顯示「尚無確認紀錄」，並顯示 `verification_status`；地圖空狀態明確顯示「目前還沒有可追溯的店家座標，因此暫不放置地圖標記」，保留 OSM attribution；手機 breakpoint 存在。這是靜態檢查，未修改前端，未宣稱完成互動回歸或部署測試。

Repo migrations 目錄文件仍記錄 6 個 SQL 檔；遠端 migration history 因連線逾時不可比對，不能宣稱遠端與 Repo 一致。未修改 schema、RLS、GRANT、店家資料或前端。

覆蓋進度僅列歷史快照：R03 83/100 候選關聯；截至 2026-11-23 的店家狀態為 68 partially_verified、15 needs_review；關聯狀態為 56 partially_verified、27 needs_review、0 verified；沒有已核實符合初始 800m 的關聯。其餘 131 個官方站點主檔當時尚未匯入。以上均待 DB 恢復後重新讀取。

恢復後優先：先確認遠端 migrations/schema/RLS/GRANT，再全表讀取 places、sources、place_sources、mrt_stations、place_mrt_stations；將本輪候選品牌逐一與現有主檔比對，並查官方租戶／店家頁、地址及近期營業證據；只將證據充分者寫入 10–20 家小批次。距離無可追溯座標或路徑仍保留 null。

已執行 AGENTS.md 第 14 節自我檢查；本輪沒有長期架構或安全規則變更，無需修訂 AGENTS.md。無 migration、schema、RLS、GRANT 或店家資料寫入。

## 第八輪每週維護（2026-12-21）

| 車站 | 最近可核實候選關聯 | 目標 | 本輪新增 | 重複略過 | 重新查核 | 資訊變動 |
|---|---:|---:|---:|---:|---:|---:|
| 台北101／世貿站（R03） | 83（最後成功讀取快照 2026-11-23） | 100 | 0 | 0（無法讀取 DB，未執行去重） | 0 | 0 |

**Supabase 狀態：** 2026-12-21 09:19（Asia/Taipei）透過既有 Primary 連線執行 get_project，Food_map（ref ummatvzyffqjhdhpnuar）仍回報 INACTIVE。依工具回傳狀態，資料庫工具在此狀態下不可用。本輪沒有執行 restore／resume，也沒有任何 DB 寫入；不在未確認費用與授權下啟動運算。

本輪新增 0、重複略過 0（無法讀取主檔，不代表已確認無重複）、重新查核 0、重要資訊變動 0。店家主檔、sources、place_sources、mrt_stations、place_mrt_stations、遠端 migration history、schema、RLS／GRANT 及 last_verified_at 空值數均無法重新核對。不得將 2026-11-23 的 R03 83 筆快照當成本輪現況。

**Repo 靜態檢查：** 已重新讀取 AGENTS.md、README.md、docs/mrt-coverage.md、docs/data-dictionary.md、docs/design-system.md、docs/map.md、根目錄 index.html，並重新列出 supabase/migrations/。Repo 目前包含 6 個 migration SQL 檔，最新為 20261116161702_use_public_community_counts_projection.sql；這只代表 Repo 內容，遠端是否已套用仍無法確認。index.html 的店家詳情直接使用 last_verified_at，null 顯示「尚無確認紀錄」，另顯示 verification_status；地圖 marker 僅使用有效且非 null 座標，保留 OpenStreetMap attribution 及無座標空狀態。這是靜態程式碼檢查，網站未修改，未執行互動回歸或部署測試。

**本輪公開資料調查：** 由於無法讀取資料庫，沒有將外部候選新增或計入覆蓋，也沒有更新任何店家的查證日期。避免重複與錯誤標記優先於湊足每站 100 家。本輪不宣稱找到足以安全匯入的新店家。

覆蓋進度只可引用最後成功快照：R03 83/100 候選關聯；2026-11-23 當時店家主檔 68 partially_verified、15 needs_review，關聯 56 partially_verified、27 needs_review、0 verified；沒有可追溯距離可確認符合初始 800m。其餘 131 個官方站點主檔當時尚未匯入。以上均待資料庫恢復後重新讀取。

**恢復後優先順序：** 1. 核對遠端 migration history、schema、RLS、GRANT；2. 讀取 places、sources、place_sources、mrt_stations、place_mrt_stations 並重新計算各站覆蓋；3. 對照既有店家重新查核營業、地址、官方網站、營業時間與價格；4. 以可靠來源進行 10–20 家小批次新增／更新；5. 以官方站點資料補齊其餘車站主檔及可追溯座標。沒有可追溯座標或步行路徑時，距離欄位維持 null。

已完成 AGENTS.md 第 14 節自我檢查：本輪沒有發現需要長期新增的規則、架構或安全流程，無需修訂 AGENTS.md。本輪沒有 migration、schema、RLS、GRANT、店家資料或前端程式碼寫入。