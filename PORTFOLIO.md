# 🤖 LINE AI 語意記帳小幫手

> 一個從本地測試到雲端部署的完整 AI 自動化工程實作，  
> 結合 LLM、Webhook、Docker、Cloud VM 與 Tunneling 技術，  
> 實現 24 小時零人工介入的智慧理財助理。

---

## 📌 一句話介紹（面試 Elevator Pitch）

> 「我用 n8n 串接 Gemini AI 和 LINE Bot，打造了一個讓使用者用說話的方式記帳的自動化系統，並且成功部署到 GCP 雲端，實現 24 小時不停機、零成本運行。」

---

## 🎯 專案動機

傳統記帳 App 需要手動選分類、輸入日期，操作繁瑣導致半途放棄。  
目標是打造一個「零門檻」的記帳體驗：

- 在 LINE 像傳訊息一樣，用自然語言記帳
- AI 自動判斷意圖、抽取資料、分類，寫入 Google Sheets
- 每天、每週自動推播消費摘要，完全不需要主動查詢

---

## ✨ 功能清單

| 功能 | 說明 |
|------|------|
| 🗣️ 自然語意記帳 | 傳「吃麥當勞 89 元」，AI 自動抓品項、金額、分類 |
| 🤔 智慧防呆追問 | 只說品項沒說金額時，AI 主動追問 |
| 📊 自然語言查詢 | 直接問「這週吃飯花多少？」，AI 撈 Sheets 即時回答 |
| 📈 跨週期比較分析 | 問「這個月」時自動與上個月比較，顯示增減幅度 |
| ⏰ 每日日報推播 | 每天早上 9 點自動推播昨日消費報告 |
| 📅 每週週報推播 | 每週一早上 9 點自動推播上週趨勢分析 |
| 💬 閒聊模式 | 非記帳訊息，AI 以理財顧問角色友善回應 |

---

## 🏗️ 系統架構

```
使用者手機 (LINE App)
     │
     │ Webhook POST
     ▼
ngrok 固定網址 (Tunneling)
     │
     ▼
n8n 自動化工作流 (Docker / GCP e2-micro)
     │
     ├──► Gemini AI API ──► 意圖識別 & 文字生成
     │
     ├──► Google Sheets API ──► 讀取 / 寫入記帳資料
     │
     └──► LINE Messaging API ──► 回覆 / 主動推播
```

### 技術選型理由

| 技術 | 選用原因 |
|------|---------|
| **n8n** | 視覺化流程設計，節點式架構易於維護與調試 |
| **Google Gemini API** | 免費額度大、中文語意理解能力強、JSON 模式輸出穩定 |
| **Google Sheets** | 無需自建資料庫，可直接瀏覽消費記錄 |
| **LINE Messaging API** | 台灣用戶基數大，Webhook 機制成熟 |
| **Docker + docker-compose** | 環境一致性，一行指令部署，重啟自動恢復 |
| **GCP e2-micro** | Free Tier 永久免費，足以支撐低流量個人服務 |
| **ngrok Static Domain** | 固定永久 HTTPS 網址，免費方案即可使用 |

---

## 🔄 Workflow 設計邏輯

### 主流程（即時對話）

```
LINE Webhook
    │
    ▼
[去重判斷] 檢查 webhookEventId，防止 LINE 重試導致重複記帳
    │
    ▼
[準備請求] 解析 LINE 事件，組建 Gemini Prompt
    │
    ▼
[Gemini 意圖識別] 輸出 JSON：intent / item / amount / category
    │
    ▼
[解析結果] 萃取結構化資料
    │
    ▼
[分流意圖 Switch]
    ├── record         → 寫入 Google Sheets → 記帳成功回覆 → LINE 回覆
    ├── query          → 讀取 Sheets → 組建查詢 Prompt → Gemini 分析 → LINE 回覆
    ├── chat           → 閒聊回覆 → LINE 回覆
    └── missing_amount → 追問金額 → LINE 回覆
```

### 排程推播流程

```
Schedule Trigger（每日 9:00 / 每週一 9:00）
    │
    ▼
讀取 Google Sheets 全部資料
    │
    ▼
組建報告 Prompt（含日期範圍、比較邏輯）
    │
    ▼
Gemini 生成報告文字
    │
    ▼
LINE Push Message API 主動推播
```

---

## 🚧 開發歷程：遇到的問題與解法

每一個障礙都是一次工程判斷的實戰，這也是整個專案最有價值的部分。

---

### 問題 1：Webhook URL 無法穿透內網

**情境**：n8n 跑在本機 `localhost:5678`，LINE 伺服器在外網，無法直接發送 Webhook。

**錯誤嘗試**：直接用 `http://localhost:5678` 設定 LINE Webhook → 驗證失敗。

**解法**：使用 **ngrok** 做網路穿透，申請 Static Domain 取得永久固定的 HTTPS 網址。

```bash
ngrok http --url=preoriginal-porkier-roberto.ngrok-free.dev 5678
```

---

### 問題 2：電腦關機 = 服務中斷

**情境**：n8n 跑在本機，關電腦就停止服務，無法 24 小時待命。

**方案比較**：

| 方案 | 優點 | 缺點 |
|------|------|------|
| 繼續本機運行 | 免費、方便開發 | 關機即中斷 |
| 購買雲端主機 | 穩定 24/7 | 有費用 |
| GCP Free Tier | 永久免費 | 資源有限 |

**選擇**：GCP Free Tier `e2-micro`，部署在 `us-central1`，完全零費用。

---

### 問題 3：GCP e2-micro 記憶體不足（OOM）

**情境**：只有 1GB RAM，n8n 在尖峰時被 OOM Killer 強制終止。

**解法**：設定 4GB Linux Swap 虛擬記憶體。

```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

**結果**：可用記憶體從 1GB 擴展至 5GB（1GB RAM + 4GB Swap）。

> **重要觀念**：Swap 解決的是「崩潰（OOM）」問題，不是「速度」問題。服務會「活著但很慢」，而非「快速正常運行」。這是免費方案的根本限制。

---

### 問題 4：ngrok 同一網址無法在兩台電腦同時運行

**錯誤訊息**：
```
ERROR: failed to start tunnel: The endpoint is already online. (ERR_NGROK_334)
```

**原因**：ngrok Static Domain 具「排他性」，同時只能一個 agent 持有。Mac 本機的舊 ngrok 仍在佔用端點。

**解法**：登入 ngrok Dashboard → Endpoints → Stop Endpoint，30 秒後重新啟動 GCP 上的 ngrok。

**工程思維**：這讓我理解 ngrok Static Domain 本質上是一個「全域排他性資源鎖」，與程式設計中的 Mutex（互斥鎖）概念相同。

---

### 問題 5：ngrok 關閉 SSH 後停止運作

**情境**：ngrok 在 SSH 前台執行，關閉視窗後進程結束，服務中斷。

**解法**：用 `nohup` 讓進程在 SSH 斷線後繼續存活。

```bash
nohup ngrok http --url=preoriginal-porkier-roberto.ngrok-free.dev 5678 > /dev/null 2>&1 &
```

| 指令片段 | 作用 |
|---------|------|
| `nohup` | 忽略 SSH 斷線的 HUP 訊號 |
| `> /dev/null` | 丟棄標準輸出，不佔磁碟 |
| `2>&1` | 錯誤輸出也一併丟棄 |
| `&` | 在背景執行 |

**進階解法（systemd 自動重啟）**：

```ini
# /etc/systemd/system/ngrok.service
[Unit]
Description=ngrok tunnel
After=network.target

[Service]
ExecStart=/usr/local/bin/ngrok http --url=preoriginal-porkier-roberto.ngrok-free.dev 5678
Restart=always
User=benyuan0328

[Install]
WantedBy=multi-user.target
```

---

### 問題 6：Gemini 回覆包含 Markdown 語法，在 LINE 顯示為亂碼

**現象**：`**粗體**`、`### 標題`、`---` 在 LINE 訊息中不會渲染，直接顯示成符號。

**解法**：Prompt 中加入「為什麼」的說明，比只說「禁止」效果更好。

```
【格式規定】這則訊息將直接顯示在 LINE 手機畫面上，
Markdown 語法完全無法渲染，所以絕對禁止使用任何 Markdown 符號。
```

**心得**：給 LLM 說明「使用場景」而非只給「規則」，是 Prompt Engineering 的核心原則：**Context over Command（脈絡勝於命令）**。

---

### 問題 7：LINE Webhook 重複觸發，導致重複記帳 ⭐

**現象**：同一筆記帳訊息，n8n 執行了兩次，Google Sheets 出現兩筆相同記錄。

**錯誤訊息**（第二次執行時）：
```
Bad request - Invalid reply token
```

**根本原因**：LINE 的 Webhook 有 **5 秒超時限制**。由於 Gemini AI 的推論需要 20~30 秒，遠超 5 秒，LINE 認為傳送失敗，自動觸發重試機制，送出第二次請求。

**執行時序分析**：
```
LINE 送出訊息
    │
    ├── n8n 第一次收到 → 開始跑 Gemini（需 20 秒）
    │
    │  [5 秒後，LINE 認為超時]
    │
    ├── LINE 自動重送 → n8n 第二次收到 → 又開始跑 Gemini
    │
    ├── 第一次完成 → 寫入 Sheets ✅ → 回覆 LINE ✅
    │
    └── 第二次完成 → 寫入 Sheets ❌（重複） → 回覆 LINE ❌（Invalid reply token，Token 已被第一次用掉）
```

**解法：在 Webhook 後加入 `webhookEventId` 去重判斷**

LINE 每則訊息都帶有唯一的 `webhookEventId`。在流程最前端加入 Code 節點，利用 n8n 的 `$getWorkflowStaticData` 記錄已處理過的 ID：

```javascript
const event = $input.first().json.body.events[0];
const eventId = event.webhookEventId ?? event.message?.id ?? Date.now().toString();

// n8n 靜態儲存，可跨次執行保存資料
const seen = $getWorkflowStaticData('global');

if (seen[eventId]) {
  // 這個 ID 已處理過，直接停止，不繼續往下跑
  return [];
}

// 標記為已處理
seen[eventId] = Date.now();

// 清除超過 1 小時的舊記錄，防止記憶體無限累積
const oneHour = 60 * 60 * 1000;
for (const id in seen) {
  if (Date.now() - seen[id] > oneHour) delete seen[id];
}

return $input.all();
```

**效果**：即使 LINE 重送訊息，第二次在最前端就被擋掉，完全不會觸發 Gemini 或 Sheets 的寫入。

**工程思維**：這是後端開發中「**冪等性（Idempotency）**」的實作。良好的系統設計應確保同一個請求無論被執行幾次，結果都一樣。

---

### 問題 8：Google Sheets 授權每 7 天自動失效

**現象**：系統運行約一週後，寫入 Google Sheets 節點突然噴出以下錯誤，導致記帳失敗：
```
The provided authorization grant (e.g., authorization code, resource owner credentials)
or refresh token is invalid, expired, revoked...
```

**根本原因**：Google Cloud Console 的 OAuth 同意畫面預設狀態為「**測試中 (Testing)**」。在測試模式下，Google 的安全機制規定 Token 的有效期只有 **7 天**，時間一到自動失效，必須重新手動授權。

**短期解法**：回到 n8n 的 Google Sheets Credential，點 **Sign in with Google** 重新登入授權。

**根本解法（防止每週壞一次）**：
1. 進入 [Google Cloud Console → OAuth 同意畫面](https://console.cloud.google.com/apis/credentials/consent)
2. 找到「發布狀態」，點擊 **「發布應用程式」**
3. 確認將狀態從「測試中」改為 **「In Production（正式版）」**
4. 回到 n8n 重新授權一次

> **注意**：改成 Production 模式不代表要送審或開放給所有人，個人使用的 App 改完之後 Token 就不再有 7 天限制，可以長期穩定運行。

**工程思維**：這讓我理解了 OAuth 2.0 的 Token 生命週期設計——測試環境故意縮短 Token 有效期，是 Google 用來防止開發者忘記關閉測試 App 的安全機制，生產環境則改用 Refresh Token 自動續期。

---

### 問題 9：Google Sheets API 未啟用，寫入時出現 Forbidden

**現象**：重新建立 OAuth 憑證後，寫入 Google Sheets 節點出現以下錯誤：
```
Forbidden - perhaps check your credentials?
Google Sheets API has not been used in project XXXXXXXXX before or it is disabled.
```

**根本原因**：建立新的 Google Cloud 專案時，**Google Sheets API 預設是關閉的**，必須手動到 API 資料庫啟用，才能讓任何程式（包含 n8n）存取 Google Sheets。

**解法**：
1. 進入 [Google Cloud Console → API 資料庫](https://console.cloud.google.com/apis/library)
2. 搜尋 **「Google Sheets API」**，點進去按 **「啟用」**
3. 順便搜尋 **「Google Drive API」**，一起啟用（Sheets 有時會需要）
4. 等待約 1 分鐘讓設定生效，回到 n8n 重新執行

**工程思維**：GCP 的設計原則是「最小權限（Least Privilege）」，所有 API 預設關閉，必須明確開啟才能使用。這個機制可以防止專案意外存取不需要的服務，是雲端安全的基本實踐。

---

## 💡 面試問答準備

### Q：為什麼選 n8n 而不是自己寫後端？
> n8n 的節點式設計讓我能快速驗證流程邏輯，同時保留用 Code 節點寫自訂邏輯的彈性。比起從零寫一個 Express 後端，n8n 讓我可以把時間投入在業務邏輯（Prompt Engineering、資料流設計），而不是基礎設施。這是一種工程效益的取捨判斷。

### Q：Gemini 如何識別使用者意圖？
> 我設計了一個結構化的 Prompt，要求 Gemini 只輸出 JSON，並定義四種 intent：`record`（記帳）、`query`（查詢）、`missing_amount`（缺少金額）、`chat`（閒聊）。n8n 的 Switch 節點根據 intent 欄位進行精確分流，避免 AI 自由發揮帶來的不確定性。

### Q：為什麼選 Google Sheets 而非 PostgreSQL？
> 對個人使用規模，Google Sheets 提供「零維護成本的資料庫 + 免費的視覺化介面」。如果系統規模擴大，直接替換 n8n 節點為 PostgreSQL 節點即可，架構替換成本極低。

### Q：這個系統的最大瓶頸是什麼？
> 瓶頸有兩個：一是 ngrok Free Tier 的連線數限制；二是 e2-micro 的 CPU 限制，高並發時 Gemini API 回應會變慢，並觸發 LINE 的重試機制。後者我透過 webhookEventId 去重判斷解決了重複記帳的問題。

### Q：你怎麼確保系統穩定性？
> 三個層次：
> 1. **硬體層**：設定 4GB Swap 防止 OOM 崩潰。
> 2. **應用層**：docker-compose 設定 `restart: always`，容器崩潰自動重啟。
> 3. **邏輯層**：實作 webhookEventId 去重，確保外部服務的重試不會造成資料污染（冪等性設計）。

---

## 💬 使用者查詢情境大全

> 系統透過 Gemini 的語意理解，使用者不需要輸入固定格式，自然說話即可。

---

### 類型 1：花費明細查詢

> 你：今天花了什麼錢？ / 這週買了哪些東西？ / 5/1 到 5/3 我花了多少？

```
統計區間：05/01 ~ 05/03

📌 05/01 鵝肉便當｜135 元
📌 05/01 午仔魚定食｜320 元
📌 05/02 Claude Pro 訂閱｜690 元

💰 共 1,145 元
💡 這幾天餐費控制得不錯，訂閱費是最大宗！
```

---

### 類型 2：分類佔比分析

> 你：這個月錢都花在哪裡？ / 這週花費分布是什麼？

```
📅 本月花費分類分析

🍔 食 1,360 元（58%）
🤖 育 690 元（29%）
🚌 行 180 元（7%）
💧 其他 150 元（6%）

💰 本月共 2,380 元
💡 餐費佔了快六成，可以從自備午餐開始省！
```

---

### 類型 3：單一品項 / 特定分類查詢

> 你：這個月咖啡花了多少？ / 這週「食」的分類花了多少？

```
🎯 查詢目標：咖啡

💰 總共花了：420 元
🔢 購買次數：4 次

📌 05/01 星巴克拿鐵｜155 元
📌 05/02 路易莎美式｜60 元

💡 平均一杯 105 元，改喝超商咖啡每月可省約 600 元！
```

---

### 類型 4：花費排行榜

> 你：這個月花最多的是什麼？ / 花費前3名是哪些？

```
🏆 本月花費前 3 名

1. 🤖 Claude Pro 訂閱 690 元
2. 🐟 午仔魚定食 320 元
3. ☕ 星巴克拿鐵 155 元

💡 訂閱費佔了將近三成，確認一下有沒有持續在用！
```

---

### 類型 5：預算控管查詢

> 你：我這個月預算是 15000 元，還剩多少可以花？

```
💰 本月已花：2,380 元
📊 剩餘預算：12,620 元（還有 84%）
📅 還有 29 天，平均每天可花 435 元

💡 目前花費控制良好，繼續保持！
```

---

### 類型 6：平均值查詢

> 你：我這個月平均一天花多少錢？ / 我平均一餐花多少？

```
💰 統計總花費：2,380 元
📅 經過天數：5 天
⚖️ 平均每天花費：476 元

💡 以一個月 30 天計算，預估月支出約 14,280 元！
```

---

### 類型 7：跨週期比較

> 你：這週跟上週比，花多了還是少了？ / 這個月跟上個月比？

```
📈 本週（05/01 ~ 05/07）：2,380 元
📉 上週（04/24 ~ 04/30）：1,820 元

差異：多花了 560 元（+31%）
主要差異：本週多了 Claude Pro 訂閱費（690元）

💡 留意固定訂閱費對月支出的累積影響！
```

---

### 類型 8：趨勢預測與超支警告

> 你：照這樣花下去，這個月會不會超過 15000？

```
📊 目前已花：2,380 元（月初 5 天）
⚖️ 日均花費：476 元
📈 預估本月總花費：14,756 元（476 × 31 天）

💡 剛好在安全線以內，但空間不多，這週稍微收手一下！
```

---

### 類型 9：閒聊與理財建議

> 你：我最近花太多錢了怎麼辦？ / 有什麼省錢的方法嗎？

AI 會根據你目前的記帳資料，給出個人化的理財建議，而非制式通用回答。

---

## ⚠️ 系統維運：常見問題排查

### `Database is not ready!` (503)
n8n 的 SQLite 被搬到 Swap 處理，讀寫速度下降導致超時。等待 1~3 分鐘或執行 `sudo docker-compose restart`。

### ngrok 網址 offline
ngrok 進程停止。重新 SSH 並執行 `nohup ngrok http --url=... 5678 > /dev/null 2>&1 &`。

### LINE Bot 無回應，排查順序：
1. `sudo docker ps` ← 確認容器存活
2. `ps aux | grep ngrok` ← 確認 ngrok 存活
3. LINE Developers Console ← 確認 Webhook URL 正確
4. n8n 後台右上角 ← 確認 Active 開關是綠色的
5. n8n Executions 頁面 ← 查看最近執行有無紅色錯誤

---

## 📊 成果量化

| 指標 | 數值 |
|------|------|
| 每月運行成本 | $0（GCP Free Tier + ngrok Free） |
| 記帳回應時間 | 約 1.5 ~ 3 秒（含 Gemini API 推論） |
| 服務可用性 | 24/7（GCP VM + Docker restart always） |
| Workflow 節點數 | 約 20 個節點，覆蓋 4 種意圖 + 2 種排程推播 |
| 解決的技術問題 | 7 個（含 OOM、Tunneling、冪等性設計） |

---

## 🗂️ 專案文件結構

```
記帳project/
├── docker-n8n/
│   ├── docker-compose.yml    # n8n 容器定義與環境變數
│   └── workflow.json         # n8n 工作流完整匯出檔
├── README.md                 # 使用說明與情境展示
└── PORTFOLIO.md              # 本作品集說明文件
```

---

## 🚀 快速重新部署

```bash
# 1. Clone 專案
git clone <your-repo> && cd 記帳project/docker-n8n

# 2. 設定環境變數
cp .env.example .env
# 填入 GEMINI_API_KEY, LINE_ACCESS_TOKEN, WEBHOOK_URL

# 3. 啟動 n8n
sudo docker-compose up -d

# 4. 啟動 ngrok（背景執行）
nohup ngrok http --url=<your-static-domain> 5678 > /dev/null 2>&1 &

# 5. 進入 n8n 匯入 workflow.json 並授權 Google Sheets
open https://<your-static-domain>
```

---

*最後更新：2026-05-02*
