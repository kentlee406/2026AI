# 第二章  Claude Code 基本指令介紹

[← 回到目錄](../README.md)

[課程講義](https://liberating-turtle-5a2.notion.site/Claude-Code-3266a246851880009d4aee830e155562?source=copy_link)

> 📌 本篇為「沒學過前後端、沒用過 Claude」的人整理。不懂的詞請看文末「名詞小字典」。

---

## 一句話總結

這一章是 **Claude Code 的「新手上路」**：學會最常用的 8 個指令、Plan Mode（先規劃再動手）、權限設定，以及 Sandbox（安全沙箱）。
全章用同一個範例貫穿：**請 Claude 做一個 Todo List（待辦清單）網頁**。

> 🚗 比喻：
> - **指令（`/help`、`/model`…）** = 儀表板上的按鈕
> - **Plan Mode** = 出發前先跟導航討論路線
> - **權限設定** = 決定哪些路 AI 可以直接開、哪些要先問你
> - **Sandbox** = 把 AI 關在「安全圍欄」裡自由活動

---

## 0. 先搞懂幾個詞

| 名詞 | 白話解釋 |
|---|---|
| **Claude Code** | Anthropic 出的 AI 寫程式助手，在「終端機」（黑底白字的指令視窗）裡對話 |
| **斜線指令（`/xxx`）** | 在 Claude Code 輸入 `/` 開頭的特殊指令，用來操作工具本身 |
| **Vite + Vue + TypeScript** | 做網頁的工具組合：Vite（開發與打包工具）、Vue（做畫面的框架）、TypeScript（有型別的 JavaScript） |
| **Commit** | Git 的「存檔點」，把目前程式碼狀態記錄下來，之後可以還原 |
| **CLAUDE.md** | 給 Claude 看的「專案說明書」，每次對話開頭它都會先讀 |
| **Context（上下文）** | Claude 目前「記得」的對話量，有上限，塞滿會變笨 |

---

## 第一節：基本語法

**課堂流程：** 先手動建立一個 Vite + Vue + TypeScript 空專案（可參考 vite.dev/guide）→ 請 Claude 加入 Tailwind（一種寫畫面樣式的工具）→ 執行 `/init` → **先手動 Commit** → 請 Claude 開發 Todo List。

### 8 個必學指令

| 指令 | 作用 | 小提醒 |
|---|---|---|
| `/help` | 列出所有指令與快捷鍵 | 忘記指令就查它 |
| `/model` | 查看／切換模型 | 推薦 **Opus、Sonnet**；不同模型速度、能力、費用不同 |
| `/init` | 掃描專案，自動產生 **CLAUDE.md** | 專案有重大變更時可再執行一次更新；也可手動編輯加入自己的規則 |
| `@檔名` | 指定在哪個檔案作業，例如 `@src/App.vue` | 讓 Claude 優先讀該檔案，減少猜錯 |
| `/status` | 查看目前用量與額度 | 避免開發到一半才發現額度用完 |
| `/context` | 查看目前對話占用多少 Context | 占比過高時回應品質會下降 |
| `/clear` | 清除對話，開始全新對話 | 做完一件事、要開始無關的新任務時用；清除後可用 `/resume` 找回 |
| `/resume` | 列出先前對話，選一個繼續 | 誤清除或隔天想接著做時用 |

### 兩個好習慣

1. **先手動 Commit 一次乾淨的狀態**（建立「還原點」）。AI 若改壞了，隨時可以回到這一刻。
2. **每次完成一個指令／任務，建議就 Commit。**

### 補充：Effort（思考深度）三等級

| 等級 | 特性 |
|---|---|
| **High（預設）** | 幾乎每次都深度思考，適合複雜推理；Token 消耗最多 |
| **Medium** | 平衡模式；官方建議適合大多數開發任務（速度、成本、品質平衡） |
| **Low** | 最省 Token，回應精簡，適合簡單任務 |

> 🐛 提醒：「AI 開發可能會有錯誤，遇到障礙就需要**手動排除**」。例如請 Claude 裝 Tailwind 失敗時，可以照官方文件手動安裝。

---

## 第二節：Plan Mode（先規劃，再動手）

預設的 Claude Code 是「**直接執行**」：收到指令就開始寫。Plan Mode 則是「**只規劃、不動手**」。

### 操作步驟
1. 復原第一節做的程式碼，回到空白狀態
2. 按 **`Shift + Tab`** 切換模式（**會持續循環切換**，注意畫面下方的模式提示）
3. 告訴 Claude 想做什麼，例如：
   ```
   我想開發一個 Todo List
   ## 技術：
   - 使用 Vue Router
   ## 使用者故事
   - 用戶可以儲存代辦，並且加入日期
   - 用戶可以為代辦加入標籤進行分類
   - 用戶可以封存特定代辦
   ```
4. **檢視計畫、來回討論**：Claude 會列出檔案結構、元件拆分、技術選擇。你可以說「我不想用 Pinia，用 ref 就好」、「元件拆細一點」
5. **追加新條件並觸發 AskUserQuestion**：例如「我還想加入 Vue Router，如果有不清楚的地方，請主動提問」→ Claude 會用選擇題反問你（例如：用 hash mode 還是 history mode？需要哪些頁面？）
6. 回答完問題，Claude 開始開發
7. 儲存後用 **`/compact`** 壓縮對話
8. 開發完成，**請 Claude 自動 Commit**（它會自己寫 commit message）

> 🎯 **Plan Mode 的核心價值：先對齊方向再動手，避免 Claude 寫了一大堆結果方向不對。**
> **User Story（使用者故事）** = 用「用戶可以……」描述需求的寫法。
> **`/compact`** = 把對話壓縮成摘要，釋放 Context 空間（建議完成一個階段就做一次）。

### 用量注意（`/status` 看得到）
| 項目 | 說明 |
|---|---|
| Current session | 當前用量限制，**約五小時重置** |
| Current week（all models） | 全模型每週限制 |
| Current week（Sonnet only） | 特定模型的每週限制 |

---

## 第三節：Claude Code 設定

### 3-1. 用 CLAUDE.md 調整 AI 的行為
發現問題：Claude 每次開發完都自動跑型別檢查／`npm run build`，等很久。
解法：在 **CLAUDE.md** 寫「開發完成後不需要自動執行 npm run build 等檢查」→ 之後它就不再自動跑。
> `CLAUDE.md` 和提示詞都可以指定「要做什麼」與「**不要做什麼**」。
> 先 `/init` 重新掃描專案，確保 Claude 對專案的認知是最新的。

### 3-2. `.claude/` 資料夾

| 檔案 | 用途 | 要 commit 嗎 |
|---|---|---|
| `CLAUDE.md` | 控制 Claude「行為規則」 | ✅ 建議（團隊共用記憶） |
| `.claude/settings.json` | 工具層級共用設定（例如哪些指令可自動執行） | ✅ 建議 |
| `.claude/settings.local.json` | **個人**設定，每人偏好不同 | ❌ 加入 `.gitignore` |

設定檔有**四個層級**：使用者、共享專案、專案本機、受管（組織管理）。詳見官方文件 code.claude.com/docs/zh-TW/settings。

### 3-3. 允許／禁止指令（權限白名單）
預設 Claude 每次要執行終端指令都會**跳出確認**。對常用的安全指令可以設白名單，讓它自動執行：

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run dev)",
      "Bash(npm run build)",
      "Bash(npm run lint)",
      "Bash(npx tsc *)",
      "Bash(npm install *)"
    ],
    "deny": [
      "Bash(curl *)",
      "Bash(rm -rf *)",
      "Read(./.env)",
      "Read(./.env.*)"
    ]
  }
}
```

- `allow` = 不用再問；`deny` = 一律拒絕；`*` = 後面接什麼都行
- `.env` 是**放密碼金鑰**的檔案，建議禁止 AI 讀取
- 設定後實測：請 Claude 做一件要跑 npm 的事，確認**不再跳出確認提示**（養成「先設定、再驗證」的習慣）

---

## 第四節：Sandbox 安全沙箱

### 4-1. 為什麼需要？
網路上有人用 **`--dangerously-skip-permissions`** 啟動參數跳過所有確認，開發很順，但 Claude 可以**不受限制地存取檔案、執行任何指令、對外連網**，出錯可能難以挽回。

> **`--dangerously-skip-permissions` = 完全不設防；Sandbox = 在安全圍欄內自由活動。**

### 4-2. 三種模式比較
| 模式 | 說明 |
|---|---|
| **預設模式** | 專案目錄外，檔案系統／網路／終端機指令都需要你授權 |
| **危險模式**（`--dangerously-skip-permissions`） | 全部跳過確認 ⚠️ |
| **Sandbox 模式** | 設定存取安全邊界（見下表） |

### 4-3. Sandbox 的規則（只針對 **Bash 指令**）

| 項目 | 規則 |
|---|---|
| 寫入 | 只能寫專案目錄與子目錄；**專案外（如 `~/.bashrc`、`/tmp`、`~/.npm`）會被擋** |
| 讀取 | 預設**可以讀整個檔案系統**（可用 `deny` 限制特定路徑） |
| 網路 | 預設**全部封鎖**，要用 `allowedDomains` 開白名單 |
| 專案內操作 | 允許 |

> ⚠️ **內建工具（Read、Write、Edit、Glob、Grep）不經過 Sandbox**，它們的防線是「你的授權提示」。

### 4-4. 啟用方式
輸入 **`/sandbox`** 開啟選單。
- macOS：內建 Seatbelt，免安裝
- Linux / Windows **WSL2**：需先安裝 `bubblewrap` 與 `socat`（Ubuntu：`sudo apt-get install bubblewrap socat`）
- **原生 Windows 目前不支援**

### 4-5. 課堂實測
| 測試 | 結果 |
|---|---|
| 用終端指令在專案**外層**建立 `test.txt` | ❌ 被擋 |
| 用終端指令修改 `../text.txt` | ❌ 被擋 |
| 用 `cat ../text.txt` **讀取**專案外檔案 | ✅ 允許（讀寫規則不同） |
| 執行 `npm run build`（專案內） | ✅ 允許（但需要連網的伺服器可能被擋） |
| `npm install axios` | ❌ 一開始失敗（網路被擋＋`~/.npm` 快取不能寫） |

### 4-6. 解決 npm 安裝失敗

```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true,
    "network": { "allowedDomains": ["*.npmjs.org", "registry.npmjs.org"] }
  },
  "permissions": {
    "allow": ["Edit(~/.npm/**)", "Read(~/.npm/**)"]
  }
}
```

- `registry.npmjs.org`：npm 官方軟體倉庫（`npm install` 實際連的網址）
- `*.npmjs.org`：萬用字元，包含官網 `www.npmjs.org` 等所有子網域
- **只開放你實際需要的網域，不要開太廣**（需要 GitHub 就再加 `github.com`）
- 之後 `npm install axios` 就能成功

### 4-7. 自動放行與排除
- **`autoAllowBashIfSandboxed: true`**：只要指令在沙箱範圍內就**自動放行**，免逐次確認
- 和第三節 `allow` 的差別：`allow` 是**逐條指令放行**；這個是**「在沙箱內就全放行」**，更適合想流暢又安全的情境
- 與沙箱不相容的指令（如 `docker`）用 `excludedCommands` 排除，改走一般權限流程：
  ```json
  { "sandbox": { "excludedCommands": ["docker"] } }
  ```

---

## 第五節：優化開發（最佳起手式）

**完整流程：**
1. 建立專案後，先 `/init` 產生 CLAUDE.md，並**手動第一次 Commit**
2. `Shift + Tab` 進 Plan Mode，描述需求：
   ```
   我想開發一個 Todo List
   ## 技術：
   - 使用 Vue Router
   - 使用 Tailwind 進行樣式管理
   - 使用 Pinia 進行狀態管理
   - 使用 LocalStorage 儲存資料，不使用外部資料庫
   ## 使用者故事
   - 用戶可以儲存代辦，並且加入日期
   - 用戶可以為代辦加入標籤進行分類
   - 用戶可以封存特定代辦
   以上內容有任何疑慮，請你主動提問
   ```
3. 討論確認後，請 Claude 把計畫**存到 `./docs` 資料夾**
4. 開始開發；過程中用 `/compact` 管理 Context（**計畫已存檔，壓縮也不會忘記方向**）
5. 完成後請 Claude Commit
6. 調整 `.gitignore`，做最終 Commit

### 哪些檔案該 commit？
| 檔案 | 建議 |
|---|---|
| `CLAUDE.md`、`.claude/settings.json` | ✅ commit（團隊共用） |
| `.claude/settings.local.json` | ❌ 放進 `.gitignore`（個人設定） |
| `./docs/`（計畫文件） | 視團隊需求 |

### Plan 要不要存進專案？
| 建議存 | 不建議存 |
|---|---|
| 複雜架構決策、需跨 session 參照或給其他 agent 用 | 一次性小功能 |
| 團隊協作（讓 reviewer 看到計畫） | 探索、實驗性質 |
| 長期大型任務（如 `docs/PLAN.md`） | 含敏感資訊（環境設定、私鑰路徑） |

### 每個新專案都建議套用的設定

```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true,
    "network": { "allowedDomains": ["*.npmjs.org", "registry.npmjs.org"] }
  },
  "permissions": {
    "allow": ["Read(./**)", "Edit(./**)", "Write(./**)", "Read(~/.npm/**)", "Edit(~/.npm/**)"],
    "deny": ["Read(./.env*)", "Read(./secrets/**)", "Bash(rm *)"]
  }
}
```
白話：開啟沙箱、放行 npm 所需網路與快取、沙箱內指令自動執行、**禁止讀密碼檔與刪除檔案**。

---

## 🎯 新手行動清單

- [ ] 在空資料夾練習 8 個指令，特別是 `/init`、`/context`、`/compact`
- [ ] 用 Plan Mode 規劃一個 Todo List，**故意追加條件**看 AskUserQuestion 怎麼問你
- [ ] 建立 `.claude/settings.json`，加入 `deny: .env`、`rm` 保護
- [ ] 在 WSL2 / Mac 試著開 `/sandbox`，親手測「寫專案外被擋」
- [ ] 每完成一階段就 Commit

---

## 📖 名詞小字典

| 名詞 | 白話解釋 |
|---|---|
| **終端機 / Bash** | 輸入文字指令的視窗 / 其中最常見的指令語言 |
| **npm** | 安裝程式套件的工具（程式界的 App Store） |
| **Vue Router / Pinia** | Vue 的「換頁」工具 / 「共用資料」管理工具 |
| **LocalStorage** | 瀏覽器內建的小型儲存空間，不需資料庫 |
| **`.gitignore`** | 告訴 Git「這些檔案不要記錄」的清單 |
| **版本控制（Git）** | 記錄程式碼修改歷史的工具 |
| **Token** | AI 計算文字量與計費的單位 |
| **白名單 / 黑名單** | allow（允許）清單 / deny（拒絕）清單 |
| **萬用字元 `*`** | 代表「任意內容」 |
| **Sandbox（沙箱）** | 限制程式活動範圍的安全隔離環境 |
| **WSL2** | 在 Windows 內執行 Linux 的功能 |
