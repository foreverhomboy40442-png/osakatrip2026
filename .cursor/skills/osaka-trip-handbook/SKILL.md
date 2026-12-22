---
name: osaka-trip-handbook
description: Maintain, update, verify, and publish the Osaka/Kyoto trip handbook (osakatrip2026). Use when editing index.html itinerary, flights, hotels, transport, boarding passes, shared mode, expenses, message board, Day tabs, games, or GitHub Pages deployment for this repo.
paths:
  - index.html
  - README.md
---

# 大阪京都行程手冊工作流程

本 skill 描述這份**單檔手機手冊**的正確改法、資料結構、互動規則與驗收步驟。改任何畫面或行程前先讀本檔；資料欄位細節見 [references/trip-data.md](references/trip-data.md)。

## 這份專案是什麼

- Repo：`osakatrip2026`，部署為 **GitHub Pages** 根目錄。
- 正式網址：`https://foreverhomboy40442-png.github.io/osakatrip2026/`
- 共享模式網址：同一頁加上 `#s=<base64 設定>`（設定含獨立 Supabase `url` / `key` / `trip`）。
- 正式內容只存在 `index.html`（CSS + HTML + `window.TRIP_DATA` + 前端腳本）。`README.md` 只寫開啟與維護說明。
- README 提到「來源專案拆檔」；**本 repo 沒有拆檔來源**。改行程、樣式、遊戲一律改這份 `index.html`。
- 私人行程：不要把訂單、憑證、QR、護照英文名以外的個資寫進公開說明、PR 描述或行銷素材文案。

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
| `#games` | 打發遊戲 | 炸彈／賽車／小朋友下樓梯 |
| `#notes` | 備忘 | `fk18-notes-v1` |

各大區塊標題下**不要加副標說明**（使用者要求移除）。遊戲內部的操作提示、共享提示可保留。

語言一律繁體中文。頁面必須離線可開：行程資料寫在檔內，不靠執行期抓行程 API。

## 標準改動流程

依任務選一條，不要跳過驗收。

### A. 改行程／航班／住宿／交通

1. 只改 `window.TRIP_DATA` 對應陣列。
2. 日期用 `YYYY-MM-DD`；`days[].date` 必須與 `trip.startDate`～`endDate` 對齊，Day 編號連續。
3. 行程 slot 的 `hotelId` 必須存在於 `hotels[].id`；點住宿會捲到對應卡片。
4. 交通卡要有 `origin` / `destination`（給地圖 iframe）與 `originLabel` / `destinationLabel`（給人看的中文）。
5. Day 3 憑證卡欄位見參考檔；`qr` 是 data URI，更新時換成真實憑證圖，不要留過期 QR。
6. 改完在瀏覽器點過：對應導覽、該日 Day 分頁、地圖「在 Google Maps 開啟」。

### B. 改登機證／乘客

1. 每位乘客必須有：`name`（機票英文名）、`zhName`（真實中文姓名）、`nick`（四人暱稱之一）、`seat`。
2. 座位依**真實人名**對應，不要把座位綁到暱稱順序。
3. 畫面主列顯示中文名＋動物頭像，英文名為次行。
4. 共享身分選中後，撕票 stub 顯示該人的中文名與座位；未選身分時顯示備援座位文字。
5. 去程／回程用左右滑與圓點切換；切 Day 1 捲到去程、切 Day 6 捲到回程，且**不要鎖死**使用者手動滑動。
6. 未劃位寫 `現場選位`，`seatsAssigned: false`。

四人對照（現行）：

| nick | zhName | 頭像 |
|---|---|---|
| 阿亭 | 江亭儀 | 🐵 |
| 阿瓜 | 郭式惠 | 🦆 |
| 茶米 | 林佳慧 | 🐶 |
| 阿萱 | 劉姿萱 | 🐤 |

新成員時同步改：`members`、乘客 `nick`/`zhName`、`FLIGHT_NICK_AVATAR`、共享層 `MEMBER_AVATARS`、遊戲頭像 map。

### C. 改畫面／互動

1. 維持 kawaii 塗鴉手帳：文青底、白卡片、柔和動畫。裝飾貼紙、粒子、營車**不得蓋住文字或按鈕**。
2. 行程拍立得／貼紙版面保持擺正，不要為了裝飾大幅旋轉卡片。
3. 切 Day 分頁時，捲回**該日行程開頭**（`.day-panel-head`），不要停在上一天捲到的中段。
4. 先選模式再開始的控制（如下樓梯單人／連線）必須點得到；進行中切換要中止本局。
5. 動畫可保留，但操作要靈敏，速度變化要平穩。

### D. 改共享模式

1. `#s=` 解析後寫入 `fk18-shared-cfg`；之後開純網址仍可連線。
2. 不要把 Supabase URL／anon key 寫進 repo 或 skill。
3. 共享層用獨立專案，資料表：`trip_messages`、`trip_expenses`、`trip_day4_votes`；遊戲走 Presence + Broadcast，不另建遊戲表。
4. 個人模式：留言板顯示「需用共享連結」；記帳與 Day 4 投票存在本機。
5. 共享模式：跳出「你是哪一位？」、顯示共享列；記帳標題改為「共享記帳」。
6. 沒有 `#s=` 時，炸彈／賽車／下樓梯連線必須提示先開共享連結；下樓梯**單人**仍可玩。

### E. 改打發遊戲

先玩再改。規則以現行行為為準，使用者沒改口就不要放寬。

**限時傳炸彈、動物狂點賽車**

- 需共享連線；全員就位後任一人按開始即同步。
- 賽車：倒數後連點加速；單人衝線也要結算；第一名有 Winner 橫幅。

**小朋友下樓梯**

- 先選「單人」或「連線」，再按開始。
- 點左／右移動；踩到階梯要站穩，走到邊緣才落下。
- 沒踩到階梯會往下掉；碰到框底地板出局；上方天花板會擠。
- 速度隨樓層**平滑**加快，站在階上與落下時體感不要忽快忽慢。關卡機制仍可每 10 階一段（移動階梯等），但捲動速度不要跳段。
- 京都妖怪可從底部伸手；碰到算失敗。
- 連線比最高樓層；單人紀錄存在 `fk18-stairs-best`。

## 本機開啟與驗收

在 repo 根目錄起靜態伺服器，例如：

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

用瀏覽器以**手機寬度**（約 390×844）走完受影響流程，不能只看一張截圖：

1. 頁首、導覽列各錨點。
2. 航班：左右滑去／回程、乘客中文名與座位、選身分後 stub。
3. 住宿 Maps 連結；行程跳住宿。
4. Day 1→Day 6 切換是否回到該日開頭。
5. Day 3 憑證與集合點地圖。
6. 交通內嵌地圖與外開連結。
7. 備忘寫入後重新整理仍在。
8. 個人記帳新增／刪除。
9. 遊戲：怎麼玩、下樓梯單人實際操作左／右與出局。
10. 若有 `#s=`：身分選擇、共享列、留言送出、共享記帳、Day 4 投票、連線遊戲提示。沒有設定就寫明「共享路徑未實測」，不要假裝連線成功。

同時用較寬桌面寬度看一次，確認沒有橫向溢出、貼紙遮字。

UI 有改時，依使用者規則做回歸：同一個狀態若也被其他區塊讀取（身分、Day、共享列），那些畫面都要再點過。

## 發布

- GitHub Pages 來源是 `main` 的 `/`。合併進 `main` 後頁面才會更新。
- 本環境若需提交：功能分支 → commit → `git push -u origin <branch>` → 用 ManagePullRequest 開 PR，base 為 `main`。
- 不要把 `#s=` 完整共享連結寫進 PR 或 README。
- 合併後若要確認上線，開正式 GitHub Pages 網址核對剛改的區塊（注意快取）。

## 不要做的事

- 不要把單檔拆成多檔，除非使用者明確要求重建來源專案。
- 不要為了行銷把真實操作改成靜態截圖輪播。若要做無聲直式短片：用真實捲動／點擊／輸入／滑動；字幕放底部獨立色帶，不覆蓋介面文字。
- 不要把共享金鑰、完整憑證 QR 內容寫進新的說明檔。
- 不要恢復區塊標題下的副標。
- 不要讓裝飾層擋住行程文字。
