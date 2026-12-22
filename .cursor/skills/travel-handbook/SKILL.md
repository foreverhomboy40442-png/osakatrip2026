---
name: travel-handbook
description: Build, update, verify, and publish a mobile travel handbook. Use when editing itinerary, flights, hotels, transport, boarding passes, shared mode, expenses, message board, Day tabs, games, or GitHub Pages for this handbook or a future trip in another country.
paths:
  - index.html
  - README.md
---

# 旅遊手冊工作流程

本 skill 描述**單檔手機旅遊手冊**的改法、資料結構、互動規則與驗收步驟。之後換國家、換城市，流程相同：先對齊該趟的 `TRIP_DATA` 與時區，再改畫面。欄位細節見 [references/trip-data.md](references/trip-data.md)。

呼叫名稱：`/travel-handbook`

## 這類手冊是什麼

- 正式內容集中在 `index.html`（CSS + HTML + `window.TRIP_DATA` + 前端腳本）。`README.md` 只寫開啟與維護說明。
- 通常部署為 **GitHub Pages** 根目錄。
- 共享模式：同一頁加上 `#s=<base64 設定>`（獨立後端 `url` / `key` / `trip`）。金鑰不進 repo。
- 若 README 提到「來源專案拆檔」，先確認本 repo 是否真有拆檔。沒有就直接改這份 `index.html`。
- 私人行程：不要把訂單、憑證、QR、完整個資寫進公開說明、PR 描述或行銷素材文案。

## 現行這一趟（可被下一趟取代）

改資料前先讀檔內現況，不要沿用過期假設。目前 repo 是：

- Repo：`osakatrip2026`
- 正式網址：`https://foreverhomboy40442-png.github.io/osakatrip2026/`
- 地區：大阪・京都；日期：`2026-11-19`～`2026-11-24`；時區：`Asia/Tokyo`
- 語言：繁體中文

換國家時至少重寫：`trip.title` / `subtitle` / `region` / `startDate` / `endDate` / `timezone`、航班時區、住宿、交通、每日行程、地圖查詢字、頁尾與 README。貨幣下拉若不再是日圓／台幣，一併改。localStorage 鍵若沿用舊前綴，同一支手機開過舊手冊可能讀到舊資料；新趟建議換新鍵名。

## 改之前

1. 從最新 `main` 開分支（本環境 Cloud Agent 分支名：`cursor/<描述>-b329`）。
2. 用 `git fetch origin main` 對齊遠端；本機 checkout 可能落後。
3. 先讀要改的區塊：`window.TRIP_DATA`、對應 `render*`、以及共享層（檔案後段 `TRIP_SHARED`）。
4. 確認改的是「資料」還是「呈現」。只改時間、地點、座位、住宿時，優先改 `TRIP_DATA`，不要複製一份新的卡片 HTML。

## 頁面結構（手機由上到下）

固定區塊 id，導覽列錨點必須對上：

| id | 導覽 | 內容來源 |
|---|---|---|
| `#top` | （頁首） | `DATA.trip` |
| `#flights` | 航班 | `DATA.flights`，登機證左右滑 |
| `#hotels` | 住宿 | `DATA.hotels` |
| `#board` | 留言 | 僅共享模式可互動 |
| `#itinerary` | 行程 | `DATA.days` + Day 分頁 |
| `#transport` | 交通 | `DATA.transportTips`，內嵌 Google 路線 |
| `#expense` | 記帳 | 個人：localStorage；共享：`trip_expenses` |
| `#games` | 打發遊戲 | 以現行遊戲子頁為準 |
| `#notes` | 備忘 | 本機 notes 鍵 |

各大區塊標題下**不要加副標說明**。遊戲內部的操作提示、共享提示可保留。

頁面必須離線可開：行程資料寫在檔內，不靠執行期抓行程 API。顯示語言跟該趟使用者一致；現行是繁體中文。

## 標準改動流程

依任務選一條，不要跳過驗收。

### A. 改行程／航班／住宿／交通

1. 只改 `window.TRIP_DATA` 對應陣列。
2. 日期用 `YYYY-MM-DD`；`days[].date` 必須與 `trip.startDate`～`endDate` 對齊，Day 編號連續。
3. 行程 slot 的 `hotelId` 必須存在於 `hotels[].id`；點住宿會捲到對應卡片。
4. 交通卡要有 `origin` / `destination`（給地圖 iframe，可用當地文字）與 `originLabel` / `destinationLabel`（給人看的顯示名）。
5. 有一日遊憑證時，欄位見參考檔；`qr` 是 data URI，更新時換成真實憑證圖，不要留過期 QR。
6. 改完在瀏覽器點過：對應導覽、該日 Day 分頁、地圖「在 Google Maps 開啟」。

### B. 改登機證／乘客

1. 每位乘客必須有：`name`（機票英文名）、`zhName`（真實中文姓名）、`nick`（成員暱稱）、`seat`。
2. 座位依**真實人名**對應，不要把座位綁到暱稱順序。
3. 畫面主列顯示中文名＋頭像，英文名為次行。
4. 共享身分選中後，撕票 stub 顯示該人的中文名與座位；未選身分時顯示備援座位文字。
5. 去程／回程用左右滑與圓點切換；切第一天可捲到去程、切最後一天可捲到回程，且**不要鎖死**使用者手動滑動。
6. 未劃位寫 `現場選位`，`seatsAssigned: false`。

本趟四人對照（換團就整表重寫）：

| nick | zhName | 頭像 |
|---|---|---|
| 阿亭 | 江亭儀 | 🐵 |
| 阿瓜 | 郭式惠 | 🦆 |
| 茶米 | 林佳慧 | 🐶 |
| 阿萱 | 劉姿萱 | 🐤 |

成員變動時同步改：`members`、乘客 `nick`/`zhName`、航班頭像表、共享層頭像表、遊戲頭像 map。

### C. 改畫面／互動

1. 延續該趟既有視覺。現行是 kawaii 塗鴉手帳：文青底、白卡片、柔和動畫。裝飾貼紙、粒子**不得蓋住文字或按鈕**。
2. 行程卡片保持好讀；不要為了裝飾大幅旋轉。
3. 切 Day 分頁時，捲回**該日行程開頭**，不要停在上一天捲到的中段。
4. 先選模式再開始的控制必須點得到；進行中切換要中止本局。
5. 動畫可保留，但操作要靈敏，速度變化要平穩。

### D. 改共享模式

1. `#s=` 解析後寫入本機共享設定鍵；之後開純網址仍可連線。
2. 不要把後端 URL／anon key 寫進 repo 或 skill。
3. 共享層用該趟獨立專案。現行資料表：`trip_messages`、`trip_expenses`、`trip_day4_votes`；連線遊戲走 Presence + Broadcast。
4. 個人模式：留言板提示需用共享連結；記帳與自由日投票存在本機。
5. 共享模式：跳出身分選擇、顯示共享列；記帳改為共享標題。
6. 沒有 `#s=` 時，連線遊戲必須提示先開共享連結；標成可單人的遊戲仍可玩。

### E. 改打發遊戲

先玩再改。規則以現行行為為準，使用者沒改口就不要放寬。換國家時可換主題，但已確認過的操作規則要保留，除非使用者重訂。

**限時傳炸彈、動物狂點賽車**

- 需共享連線；全員就位後任一人按開始即同步。
- 賽車：倒數後連點加速；單人衝線也要結算；第一名有 Winner 橫幅。

**小朋友下樓梯（現行）**

- 先選「單人」或「連線」，再按開始。
- 點左／右移動；踩到階梯要站穩，走到邊緣才落下。
- 沒踩到階梯會往下掉；碰到框底地板出局；上方天花板會擠。
- 速度隨樓層**平滑**加快，站在階上與落下時體感不要忽快忽慢。
- 底部障礙碰到算出局。
- 連線比最高樓層；單人紀錄存在本機最佳鍵。

## 本機開啟與驗收

在 repo 根目錄起靜態伺服器，例如：

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

用瀏覽器以**手機寬度**（約 390×844）走完受影響流程，不能只看一張截圖：

1. 頁首、導覽列各錨點。
2. 航班：左右滑、乘客中文名與座位、選身分後 stub。
3. 住宿地圖連結；行程跳住宿。
4. 每一天 Day 分頁是否回到該日開頭。
5. 有憑證的日子：憑證與集合點地圖。
6. 交通內嵌地圖與外開連結。
7. 備忘寫入後重新整理仍在。
8. 個人記帳新增／刪除。
9. 遊戲：怎麼玩，以及可單人的遊戲實際操作與結束條件。
10. 若有 `#s=`：身分選擇、共享列、留言、共享記帳、自由日投票、連線遊戲提示。沒有設定就寫明「共享路徑未實測」，不要假裝連線成功。

同時用較寬桌面寬度看一次，確認沒有橫向溢出、裝飾遮字。

UI 有改時做回歸：同一個狀態若也被其他區塊讀取（身分、Day、共享列），那些畫面都要再點過。

## 發布

- GitHub Pages 來源通常是 `main` 的 `/`。合併進 `main` 後頁面才會更新。
- 本環境若需提交：功能分支 → commit → `git push -u origin <branch>` → 用 ManagePullRequest 開 PR，base 為 `main`。
- 不要把 `#s=` 完整共享連結寫進 PR 或 README。
- 合併後若要確認上線，開正式 Pages 網址核對剛改的區塊（注意快取）。

## 換國家時的最低清單

1. 新 repo 或新分支：標題、日期、時區、地區、天數。
2. 重寫航班（含當地時區）、住宿、交通、每日行程、地圖關鍵字。
3. 重寫成員、中文名、頭像、共享 `trip` id。
4. 更新 README 網址與功能說明。
5. 清掉或改名舊 localStorage 鍵，避免讀到上一趟資料。
6. 用本 skill 的驗收清單走手機與桌面。

## 不要做的事

- 不要把單檔拆成多檔，除非使用者明確要求。
- 不要為了行銷把真實操作改成靜態截圖輪播。若要做無聲直式短片：用真實捲動／點擊／輸入／滑動；字幕放底部獨立色帶，不覆蓋介面文字。
- 不要把共享金鑰、完整憑證 QR 內容寫進新的說明檔。
- 不要恢復區塊標題下的副標。
- 不要讓裝飾層擋住行程文字。
