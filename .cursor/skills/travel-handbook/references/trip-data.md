# TRIP_DATA 欄位

資料在 `index.html` 的 `window.TRIP_DATA`。改完必須仍是合法 JavaScript 物件字面量。換國家時欄位結構可沿用，內容全部換成該趟。

## trip

| 欄位 | 說明 |
|---|---|
| `title` | 頁首大標 |
| `subtitle` | 頁首副標（區塊標題下的副標已取消，這裡仍用） |
| `startDate` / `endDate` | `YYYY-MM-DD`，用來算倒數與「旅途已結束」 |
| `timezone` | 當地時區，如 `Asia/Tokyo`；換國家必須改 |
| `region` | 頁首地區字樣 |

## members

成員暱稱字串陣列，順序影響身分選擇與部分列表，但**登機證座位不依這個順序**，依乘客物件上的人名。

## flights[]

必要：`id`（`outbound` / `return`）、`direction`、`airline`、`flightNo`、`bookingRef`、`date`、`weekday`、`dep`、`arr`、`duration`、`stops`、起迄機場欄位（`fromCode`…`toTz`）、`seatsAssigned`、`baggageSummary`、`passengers`、`note`。

`passengers[]`：

| 欄位 | 說明 |
|---|---|
| `name` | 機票英文名 |
| `zhName` | 真實中文姓名（畫面主顯示） |
| `nick` | 對應 `members` 的暱稱，用來配頭像與「是我」 |
| `seat` | 真實座位，或 `現場選位` |
| `checked` / `carry` | 行李 |
| `extra` | 可空 |

## hotels[]

`id`、`name`、`nightsLabel`、`nights`（日期陣列）、`area`、`mapsUrl`、`tip`。

行程 slot 用 `hotelId` 連到這裡。

## days[]

`day`（數字）、`date`、`weekday`、`title`、`summary`、`slots[]`。自由日加 `isFreeDay: true`。有一日遊憑證時加 `booking`。

`slots[]`：`time`、`title`、`detail`、`type`（交通／住宿／景點／用餐／自由）。可選 `hotelId`、`place`、`mapsUrl`。

天數不固定。改天數時同步：頁首「N 天」、Day 分頁、若有「第一天對去程、最後一天對回程」的航班預設滑動。

現行這一趟是六日大阪・京都；下一趟以新 `days[]` 為準。

## days[].booking（一日遊憑證）

`platform`、`tourName`、`tourNameEn`、`package`、`lead`、`dateLabel`、`quantity`、`bookingRef`、`voucher`、`qr`（data URI）、`meetPoint`、`meetPointMapsUrl`、`meetTime`、`included[]`、`excluded[]`、`note`。

`lead` 維持遮罩。`qr` 過期就整段替換。

## day4Options[] 或自由日選項

鍵名以檔內現況為準。現行是 `day4Options[]`：`id`、`title`、`detail`。個人模式勾選存在本機；共享模式寫投票表。

## transportTips[]

`title`、`detail`、`origin`、`destination`、`originLabel`、`destinationLabel`、`mode`（`transit` 或 `walking`）。

地圖 iframe 用 origin／destination；畫面路線文字用顯示用 Label。

## localStorage 鍵（現行這一趟）

| 鍵 | 用途 |
|---|---|
| `fk18-shared-cfg` | `#s=` 解析後的共享設定 |
| `fk18-member` | 目前身分暱稱 |
| `fk18-expense-v1` | 個人記帳 |
| `fk18-notes-v1` | 備忘 |
| `fk18-day4-v1` | 個人自由日勾選 |
| `fk18-stairs-best` | 下樓梯單人最佳樓層 |

不要無故改這些鍵名，否則這一趟使用者本機資料會讀不到。新開一趟手冊時，改用新前綴，避免跟舊趟資料混在同一支手機。
