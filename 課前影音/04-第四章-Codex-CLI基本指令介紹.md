# 第四章  Codex Cli 基本指令介紹
[課程講義](https://liberating-turtle-5a2.notion.site/Codex-3266a2468518801fa3f8cf7868931c09?source=copy_link)
[← 回到目錄](../README.md)

> 📌 本篇為「沒學過前後端、沒用過 AI 工具」的人整理。不懂的詞請看文末「名詞小字典」。
> 本章與第二章（Claude Code）用**同一套流程**，只是換成 OpenAI 的 **Codex CLI**。建議先看第二章，會更好懂。

---

## 一句話總結

**Codex CLI** 是 OpenAI 做的「AI 寫程式助手」，跟 Claude Code 是同類工具（都在終端機裡對話、能直接改你的專案檔案）。
學會它只要掌握四件事：**基本指令、Plan Mode、AGENTS.md、權限設定（config.toml）**。

> 🔁 對照表（Claude Code ↔ Codex CLI）
>
> | 功能 | Claude Code | Codex CLI |
> |---|---|---|
> | 專案記憶檔 | `CLAUDE.md` | **`AGENTS.md`** |
> | 設定檔 | `.claude/settings.json` | **`.codex/config.toml`** |
> | 清除對話 | `/clear` | **`/new`** |
> | 進入規劃模式 | `Shift + Tab` | **`/plan` 或 `Shift + Tab`** |

---

## 第一節：基本語法

**課堂流程：** 手動建立 Vite + Vue + TypeScript 空專案（參考 vite.dev/guide）→ 請 Codex 加入 Tailwind → `/init` → **先手動 Commit** → 請 Codex 做 Todo List。

| 指令 | 作用 | 小提醒 |
|---|---|---|
| `/model` | 查看／切換模型 | 建議選名稱帶 **Codex** 的模型，那是針對開發優化過的 |
| `/init` | 掃描專案，產生 **AGENTS.md**（專案記憶） | 專案大改時可再執行一次；也可手動編輯加規則 |
| `@檔名` | 指定作業檔案（如 `@src/App.vue`） | 減少它猜錯檔案 |
| `/status` | 查看目前用量與額度 | `5h limit`：約五小時重置；`Weekly limit`：每週限制 |
| `/statusline` | **自訂畫面下方的狀態列** | 不用每次打 `/status`；空白鍵勾選要顯示的項目，`← →` 調整順序 |
| `/new` | 建立全新對話 | 完成任務、開始無關新任務時用 |
| `/resume` | 回復先前對話 | 誤清除或隔天接續時用 |

### 好習慣（跟 Claude 章節一樣）
1. **先手動 Commit 一次乾淨狀態**，建立「還原點」
2. AI 開發可能出錯，遇到障礙要**手動排除**（例如 Tailwind 安裝失敗就照官方文件手動裝）

---

## 第二節：Plan Mode（先規劃，再動手）

Codex 預設也是「直接執行」。**切換到 Plan Mode，它只規劃、不動手。**

### 步驟
1. 輸入 **`/plan`** 或按 **`Shift + Tab`**（會持續循環切換，注意畫面顯示的模式）
2. 說出需求：
   ```
   我想開發一個 Todo List
   ## 技術：
   - 使用 Vue Router
   ## 使用者故事
   - 用戶可以儲存代辦，並且加入日期
   - 用戶可以為代辦加入標籤進行分類
   - 用戶可以封存特定代辦
   ```
3. **檢視計畫、來回調整**：例如「我不想用 Pinia，用 ref 就好」、「元件拆細一點」
4. **追加條件觸發 AskUserQuestion**：「我還想加入 Vue Router，有不清楚請主動提問」→ Codex 會用選擇題反問（hash mode 或 history mode？需要哪些頁面？）
5. 回答後開始開發
6. 階段完成用 **`/compact`** 壓縮對話
7. 請 Codex 自動 **Commit**（它會自己產生 commit message）

> 🎯 **核心價值：先對齊方向再動手，避免 AI 寫了一大堆結果方向不對。**
> **User Story（使用者故事）** = 用「用戶可以……」描述需求。

---

## 第三節：AGENTS.md（用規則調整 AI 行為）

### 3-1. 更新專案記憶
做完 Todo List 與 Vue Router 後，專案結構已改變。請 Codex：
```
依目前專案實際內容更新 AGENTS.md
```
確保 AI 對專案的認知是最新的。

### 3-2. 用 AGENTS.md 修正「太愛自動檢查」
**問題**：Codex 每次開發完都自動跑 TypeScript 型別檢查，等很久。
**解法**：在 AGENTS.md 寫規則：
```
除非我要求，否則不要自動執行型別檢查或測試（例如 npm run typecheck / npm run test / npm run build）
```
再做一次小改動（如調整按鈕 hover 效果），**驗證**它不再自動跑檢查。

> 💡 **AI 的預設行為不一定符合你的需求，用 AGENTS.md 把規則「固定下來」。**

---

## 第四節：Codex 設定

> Codex 的設定核心就三件事：**設定檔在哪、沙箱（sandbox）、是否允許網路（network）**。

### 4-1. 設定檔放哪？
Codex **沒有** `.claude/settings.json`，改用 **`config.toml`**：

| 範圍 | 路徑 | 說明 |
|---|---|---|
| 全域 | `~/.codex/config.toml` | 這台電腦通用 |
| 專案 | `<專案>/.codex/config.toml` | **可 commit 給團隊**（建議用這個） |

⚠️ 專案必須被 Codex「**信任**」才會讀取專案的 `config.toml`。
> **TOML** 是一種設定檔格式，寫法像 `名稱 = "值"`，比 JSON 好讀。

### 4-2. `workspace-write` 不是「全權限」
- 意思：Codex 可以在 **workspace（你的專案資料夾）內**讀寫檔案與執行指令
- **預設沒有網路**，所以 `npm install`（要連網下載）會失敗
- `npm run dev` / `build` 多半是本機編譯，**通常可以跑**
- ❌ 不行：連網下載（`npm install`、`curl`），除非明確開啟網路

### 4-3. 基本款設定

```toml
# 讓 Codex 可以在專案內修改檔案並跑指令
sandbox_mode = "workspace-write"
# 需要你同意才做「升權行為」（例如連網、跳出工作目錄）
approval_policy = "on-request"
```

| `approval_policy` | 說明 |
|---|---|
| `untrusted` | 較嚴格，比較常問 |
| `on-request` | **推薦**：需要升權時才問 |
| `never` | 完全不問，**風險最高，不建議** |

### 4-4. 需要 `npm install`：開啟網路

```toml
sandbox_mode = "workspace-write"
approval_policy = "on-request"

[sandbox_workspace_write]
network_access = true
```
驗證：`npm install <套件>` 不再因 "network restricted" 失敗，但可能出現「**無法存取 `~/.npm`**」的錯誤。

### 4-5. 開放可寫入目錄

```toml
[sandbox_workspace_write]
network_access = true
writable_roots = ["~/.npm"]
```
之後 `npm install` 就不會報錯了。

### 4-6. 課堂權限實測
請 Codex 用終端指令在**專案外層**建立 `test.txt` 或修改 `../text.txt` → **預設無法直接創建，需取得許可**，因為不在專案目錄內。沙箱確保指令只能在專案目錄內寫檔，防止意外改到系統設定。

---

## 第五節：優化開發（不需額外審核的流程）

1. 建立 Vite 專案
2. 建立 `.codex/config.toml`：
   ```toml
   sandbox_mode = "workspace-write"
   approval_policy = "on-request"

   [sandbox_workspace_write]
   network_access = true
   writable_roots = ["~/.npm"]
   ```
3. 請 Codex「為專案加入 Tailwind 4」→ 執行 `/init` 產生 AGENTS.md → **手動第一次 Commit**
4. `Shift + Tab` 進 Plan Mode，把需求講清楚：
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
   如果有任何問題，可以先詢問我
   ```
5. 討論確認後，請 Codex 把計畫存到 `./docs`
   > ⚠️ **Plan Mode 下 Codex 無法存檔**，它會要你先退出 Plan Mode 才能存。
6. 開始開發；完成一階段（例如 Router + 基本 CRUD）就 `/compact`
7. 完成後 Commit

**之後就是循環：Plan Mode 寫計劃 → Codex 開發 → Git Commit → 重複。**

### 計畫要不要存進專案？
| 建議存（並 commit） | 不建議存 |
|---|---|
| 複雜架構決策、跨 session 參照、給其他 agent 用 | 一次性小功能 |
| 團隊協作（reviewer 要看計畫） | 探索、實驗性質 |
| 長期大型任務（如 `docs/PLAN.md`） | 含敏感資訊（環境設定、私鑰路徑） |

---

## 🎯 新手行動清單

- [ ] 在空專案跑 `/init`、`/status`、`/statusline`、`/new`、`/resume`
- [ ] 用 `/plan` 規劃 Todo List，故意追加條件看 AskUserQuestion
- [ ] 在 `.codex/config.toml` 設好 `workspace-write` + `on-request`
- [ ] 需要 `npm install` 時才開 `network_access`
- [ ] **避免 `approval_policy = "never"`**
- [ ] 每完成一階段就 Commit

---

## 📖 名詞小字典

| 名詞 | 白話解釋 |
|---|---|
| **Codex CLI** | OpenAI 的終端機 AI 寫程式工具 |
| **AGENTS.md** | Codex 的專案說明書（類似 CLAUDE.md） |
| **TOML** | 一種設定檔格式 |
| **Sandbox（沙箱）** | 限制程式活動範圍的安全隔離環境 |
| **workspace** | 你的專案資料夾 |
| **approval policy** | 什麼情況下要先問你同意 |
| **升權行為** | 超出預設範圍的動作（如連網、改專案外檔案） |
| **Context / `/compact`** | AI 的記憶容量 / 壓縮對話釋放空間 |
| **Commit** | Git 的存檔點 |
| **npm** | 安裝程式套件的工具 |
| **Vite / Vue / Tailwind / Pinia** | 做網頁用的開發工具、畫面框架、樣式工具、共用資料管理工具 |
