# 第一場｜AI Agentic Coding TooL （Claude Code） x SDD 實戰開發技巧
[← 回到目錄](../README.md)
[講義連結](https://liberating-turtle-5a2.notion.site/33b6a246851880609a50eebcb9b976f9)

> 📌 本篇筆記是為「沒學過前後端、也沒用過 Claude Code」的人整理的。
> 看到不懂的名詞，先翻到最下面的「名詞小字典」。

---

## 一句話總結

**這一場教你兩件事：**
1. **先把環境設好**：告訴 Claude Code「這個專案的規則是什麼」、「哪些事你可以做、哪些不行」。
2. **SDD（先寫規格，再讓 AI 寫程式）**：不要邊聊邊亂寫，先把「要做什麼」寫成文件，AI 才不會做歪。

> 🍳 比喻：Claude Code 像一位很會煮菜的新廚師。
> - **CLAUDE.md** = 貼在廚房牆上的「本店規矩」
> - **權限設定** = 決定廚師能不能碰瓦斯、能不能出門採買
> - **SDD** = 先寫好「今天的菜單與食譜」，再叫廚師開工，而不是客人邊走邊喊「隨便弄點什麼」

---

## 0. 先搞懂：Claude Code 是什麼？

- **Claude Code** 是 Anthropic 做的 **AI 寫程式助手**，安裝後在「終端機（黑底白字的指令視窗）」裡跟它對話。
- 跟網頁版 ChatGPT / Claude 最大的差別：它**可以直接動你電腦裡的檔案、執行指令**，像一位坐在你旁邊的工程師，這類工具叫 **Agentic Coding Tool**（會自己動手的 AI 寫程式工具）。
- 因為它「能動手」，所以**權限與安全設定**特別重要。這也是本場花很多時間講設定的原因。

---

## 1. 搞定環境，開發就會順

講師用「開發一個筆記工具」示範：先在「完全沒設定」的狀態開始，手動建立初始環境，再請 Claude Code 用 Plan 模式接手。

### 1-1. Claude Code 的三種模式

| 模式 | 白話說明 | 什麼時候用 |
|---|---|---|
| **Default（預設）** | 每改一個檔案都先問你「可以嗎？」 | 一般開發，想每一步都掌控 |
| **Plan（規劃）** | 只**看、想、寫計畫**，不會改任何檔案 | 需求還很模糊、任務很大，想先對齊方向 |
| **Auto-accept edits（自動接受編輯）** | 改檔案不再問你，直接改 | 方向已確定、只是重複性的機械工作 |

> 💡 新手建議：**先用 Plan 模式討論 → 確認計畫 → 再切到 Default 或 Auto-accept 執行。**

### 1-2. CLAUDE.md：Claude 的「專案說明書」

- 一個普通的文字檔（格式叫 **Markdown**，就是用 `#`、`-` 寫的簡單排版文字）。
- **Claude Code 每次啟動都會自動讀它**，就像員工每天上班前先看一次公司規章。
- 裡面通常寫：
  - 這個專案用什麼技術（技術棧）
  - 命名規則、程式風格
  - **禁止做的事**、**一定要遵守的事**
- 可以輸入 `/init` 讓 Claude 自動產生初稿。⚠️ 自動產生的通常很籠統，**要自己手動修改**。
- **保持精簡！** 太長會浪費 token（可以理解為 AI 的「閱讀額度」，字越多越貴、越容易分心）。

### 1-3. `.claude` 資料夾：權限與工具設定

專案裡常見的結構：

```
my-project/
├── CLAUDE.md                 # 專案規則（給 AI 看的說明書）
├── CLAUDE.local.md           # 專案規則（偏個人習慣，不分享給團隊）
├── .claude/
│   ├── settings.json         # 權限設定（會一起進版本控制，團隊共用）
│   ├── settings.local.json   # 權限設定（只有自己用，不進版本控制）
│   └── skills/               # 自訂技能，擴充 Claude 的能力
├── src/                      # 程式碼放這
└── package.json              # 專案的「成分表」（用了哪些套件）
```

**設定有「層級」，範圍由大到小：**

| 層級 | 路徑 | 影響範圍 | 要不要分享給團隊 |
|---|---|---|---|
| 使用者層級 | `~/.claude/` | 你電腦上所有專案 | 否 |
| 專案層級（共用） | `專案/.claude/settings.json` | 這個專案 | 是 |
| 專案層級（個人） | `專案/.claude/settings.local.json` | 這個專案 | 否 |
| 企業層級 | 組織管理員後台 | 整個公司 | 統一管控 |

> 「版本控制」= **Git**，一種記錄程式碼每次修改歷史的工具（像 Word 的「修訂記錄」，但更強大）。

---

## 2. 權限系統：決定 Claude 能做什麼

### 2-1. 兩種「手」：內建工具 vs Bash 指令

- **內建工具**：Claude 自帶的手，例如 `Read`（讀檔）、`Edit`（改檔）、`Write`（建檔）、`WebFetch`（抓網頁）。
- **Bash 指令**：Claude 去「使用你電腦的終端機指令」，例如 `npm`、`git`。設定時要寫成 `Bash(指令)` 的格式。

設定範例（寫在 `settings.json`）：

```json
{
  "permissions": {
    "allow": ["Edit", "Write", "Bash(npm install *)", "Bash(git status)"],
    "deny":  ["Bash(rm -rf *)", "Bash(sudo *)", "Bash(git push *)"]
  }
}
```

- `allow` = 白名單，**直接放行，不用再問**
- `deny` = 黑名單，**直接拒絕**
- `*` = 萬用字元，代表「後面接什麼都算」

> ⚠️ **超重要陷阱**：`deny` 只擋「那一個工具」。
> 例如擋了 `Read(.env)`（禁止用讀檔工具讀密碼檔），Claude 還是可能用 `Bash(cat .env)` 繞過去讀。
> 要擋就兩邊都要寫，或靠「沙盒」在系統層級封鎖。

### 2-2. 各模式下的預設行為

| 動作 | Default | Accept Edits | Plan |
|---|---|---|---|
| 讀取檔案 | 自動允許 | 自動允許 | 自動允許 |
| 編輯檔案 | 需要確認 | 自動允許 | **封鎖** |
| 執行 shell 指令 | 需要確認 | 需要確認 | 需要確認 |
| 網路請求 | 需要確認 | 需要確認 | 需要確認 |

### 2-3. 沙盒（Sandbox）：在「玩具房」裡執行

- **沙盒 = 一個被圍起來的安全區域**，Claude 執行的指令只能在這裡面活動，出界會被系統擋下（顯示 `EPERM` = 權限不足）。
- 要手動輸入 `/sandbox` 才會開啟。
- **兩層是獨立的防護，必須兩層都過才能執行：**
  1. **Permission（權限）系統**：管 Read / Edit / Write
  2. **Sandbox（沙盒）**：只管 Bash 指令和它產生的子程序（包含檔案系統與網路白名單）

### 2-4. 你的作業系統決定能不能用沙盒

| 項目 | Windows 原生 | WSL 1 | WSL 2 |
|---|---|---|---|
| 沙盒支援 | ❌ 無 | ❌ 無 | ✅ 有 |
| 安全性 | 最低 | 低 | 最高 |
| 設定難度 | 低 | 中 | 中 |

> **WSL** = 在 Windows 裡面跑一個 Linux 的功能。
> **Windows 使用者**如果不用沙盒，建議：① 用 Docker 容器 / VSCode Dev Container 隔離，或 ② 把 `permissions` 的 allow / deny 寫得很清楚。

### 2-5. 七個常見情境（遇到就不會慌）

| 情境 | 會發生什麼 | 解法 |
|---|---|---|
| 讀專案「外面」的檔案 | `Read` 會跳出詢問；`cat` 卻直接通過 | 用 `--add-dir` 或 `additionalDirectories` 加入資料夾 |
| 終止佔用 port 的程式（kill） | 查得到，但 `kill` 被擋 | 自己在終端機執行，或在 Claude 輸入列打 `! kill <PID>` |
| `npm install` 安裝套件 | 可能失敗（要寫快取到 `~/.npm`） | 在設定允許 `~/.npm` 寫入 |
| `git push` | 跳出權限詢問（需要網路） | 想完全禁止就放進 `deny` |
| `sudo`、`rm -rf *` | 危險！ | **直接放進 `deny`** |
| 編輯專案外的檔案 | 被擋 | 加入 `additionalDirectories` |
| 連外部網站 API（`curl`） | 被擋（403） | 把網域加進 `sandbox.network.allowedDomains` |

**重點整理：**
1. Sandbox 和 Permission 是**兩層獨立防護**。
2. `deny` 規則**不會跨工具**自動套用。
3. 修改設定後，**要重開對話才生效**。

### 2-6. 課程提供的安全設定範本

```json
{
  "permissions": {
    "allow": ["Edit(~/.npm/**)", "Read(~/.npm/**)"],
    "deny": ["Bash(rm -rf *)", "Bash(sudo *)", "Bash(git push *)", "Bash(git reset --hard *)"]
  },
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true,
    "network": {
      "allowLocalBinding": true,
      "allowedDomains": ["registry.npmjs.org", "github.com", "*.githubusercontent.com"]
    }
  }
}
```

白話翻譯：
- 允許寫 npm 快取資料夾
- **禁止**：強制刪除、管理員權限、直接上傳到 GitHub、強制還原版本
- 開啟沙盒；沙盒內的指令自動放行；只能連上 npm 與 GitHub 等白名單網站

### 補充：Claude Code vs Codex CLI（OpenAI 的類似工具）

| 項目 | Claude Code | Codex CLI |
|---|---|---|
| 沙盒預設 | 關閉，要手動開 | 預設開啟 |
| 網路預設 | 允許連外，靠白名單管 | 預設完全斷網 |
| Windows 沙盒 | 不支援（規劃中） | 支援 |
| Hooks（事件自動觸發） | 支援 | 無 |

---

## 3. SDD：先寫規格，再讓 AI 寫程式

### 3-1. 什麼是 SDD？

**SDD = Spec-Driven Development（規格驅動開發）**

- **Vibe Coding（憑感覺寫）**：邊聊邊寫，想到什麼講什麼 → 快，但容易失控、改到後面全亂。
- **SDD**：**動手前先產出完整規格文件**，設計階段與實作階段明確分開。

> 🏠 比喻：蓋房子。Vibe Coding 像是工人邊蓋邊問屋主「這裡要不要窗戶？」；SDD 是**先拿到建築藍圖**，再開工。

### 3-2. SDD 典型流程（對應到 Claude Code 的功能）

| 階段 | 做什麼 | Claude Code 對應功能 |
|---|---|---|
| 專案理解 | 讓 AI 認識這個專案 | `CLAUDE.md`、原始碼 |
| 需求定義 | 跟 AI「討論」要做什麼 | 對話 + `AskUserQuestion`（AI 用選擇題訪問你） |
| 技術規劃 | 只分析、不修改，產出計畫 | **Plan Mode** |
| 任務拆分 | 把計畫切成待辦清單 | Plan Mode |
| 實作 | 照計畫執行 | Edit / Write / Bash |

### 3-3. 三大 SDD 工具比較

| 項目 | GitHub Spec Kit | OpenSpec | Amazon Kiro |
|---|---|---|---|
| 類型 | 開源工具包 | 輕量框架（可當 Claude Skill 用） | 獨立 IDE（像 VS Code 的分支） |
| 核心流程 | Specify → Plan → Tasks → Implement | Proposal → Specs → Design → Tasks → Implement | User Stories → Technical Design → Tasks |
| 特色 | **Constitution（專案憲法）**：定義不可違反的原則 | 變更生命週期：提案→實作→歸檔 | Steering Files + Agent Hooks |
| 費用 | 免費 | 免費 | 預覽版免費，正式版 $20/月起 |
| 適合誰 | 已有 AI 工具，想加 SDD 流程 | 想在 Claude Code 裡直接用 | 想要一體化 IDE |

> **IDE** = 整合開發環境，就是「專門寫程式的編輯器」（例如 VS Code）。

#### (A) Amazon Kiro：三份文件接力

1. `requirements.md` → **要做什麼**（用 EARS 格式：`WHEN [條件] THE SYSTEM SHALL [行為]`，一種讓需求不含糊的句型）
2. `design.md` → **怎麼做**（架構圖、技術選擇）
3. `tasks.md` → **執行步驟**（每個任務小到可一次完成）

另外有 `.kiro/steering/` 放「專案長期知識」：`product.md`（產品是什麼）、`structure.md`（目錄與風格）、`tech.md`（用什麼技術）。
講師心得：「**跑起來真的超兇、超久的**，小東西都可以跑到讓他自己失憶。」

#### (B) OpenSpec：三步走

```bash
npm install -g @fission-ai/openspec@latest   # 安裝
openspec init                                # 初始化
```
在 Claude Code 裡：`/opsx:propose`（提案）→ `/opsx:apply`（實作）→ `/opsx:archive`（歸檔）

產出文件：`proposal.md`（為什麼做）、`design.md`（怎麼做）、`tasks.md`（打勾清單）、`specs/`（規格變更）。
**Delta specs** = 只記錄「這次改了什麼」的差異紀錄。

#### (C) GitHub Spec Kit：五個指令

| 指令 | 作用 |
|---|---|
| `/speckit.constitution` | 先立「專案憲法」 |
| `/speckit.specify` | 描述要做什麼、為什麼（不談技術） |
| `/speckit.clarify` | AI 反過來訪談你，釐清模糊處 |
| `/speckit.plan` | 給技術方向，產出實作計畫 |
| `/speckit.tasks` | 拆成任務清單 |
| `/speckit.implement` | 開始寫程式 |

### 3-4. 三種規範強度（很實用的觀念）

| 等級 | 誰來執行 | 例子 | 特性 |
|---|---|---|---|
| **硬性規範** | 工具（確定性） | ESLint、型別檢查、CI 關卡 | 不過就是不過，沒得商量 |
| **半強制規範** | AI 自我審查 | Spec Kit 的 constitution.md | 原則上遵守，但 AI 有機率漏看 |
| **軟性規範** | 靠自律 | CLAUDE.md | 沒有任何執行機制 |

> 結論：**重要的底線，要交給「硬性工具」；CLAUDE.md 只是建議。**

### 3-5. 講師整理的通用 SDD 六階段

```
Stage 0 專案背景文件 → Stage 1 需求規格（User Story）→ Stage 2 設計文件
→ Stage 3 任務拆分 → Stage 4 開發執行 → Stage 5 歸檔更新（再回到 Stage 0 或下一個需求）
```
- **User Story**（使用者故事）寫法：「身為 ○○，我想要 ××，以便於 ZZ」。
- **Acceptance Criteria（驗收標準）**：明確定義「做到什麼程度才算完成」。
- Stage 4 的 AI **不該再做設計決策**，照任務做就好。
- Stage 5 很重要：更新文件，**讓下次開發仍有正確的背景資料**。

---

## 4. 不另外裝工具，用 Claude Code 自己做 SDD

講師的作法：**把 Claude Code 改造成符合 SDD 的樣子**。

1. 建好基本環境：`CLAUDE.md` + `settings.json`
2. 請 Claude 建立以下文件結構（每份都要寫得極度詳細）：

```
CLAUDE.md                # 專案概述 + 常用指令 + 關鍵規則
docs/
├── README.md            # 專案介紹、快速開始
├── ARCHITECTURE.md      # 架構、目錄結構、資料流
├── DEVELOPMENT.md       # 開發規範、命名規則
├── FEATURES.md          # 功能清單與完成狀態
├── TESTING.md           # 測試規範
├── CHANGELOG.md         # 更新日誌
└── plans/               # 開發計畫
    └── archive/         # 已完成的計畫歸檔
```

3. 進入 **Plan Mode** 開發，計畫存到 `docs/plans/`（檔名：`YYYY-MM-DD-功能名.md`，內容照 User Story → Spec → Tasks）
4. 完成後把計畫移到 `archive/`，並更新 `FEATURES.md` 與 `CHANGELOG.md`
5. Commit（存檔到版本控制）收工

**判斷什麼要寫進文件的標準：**「如果開發者不知道這件事，會不會影響其他模組的開發？」會，才需要寫。

> 文件超過約 500 行時，建議拆成子資料夾，主文件只留概述與連結。

### 一個 Skill 搞定初始化：`init-project-docs`

講師把上述流程做成一個 Skill（放在 `.claude/skills/init-project-docs/SKILL.md`），會自動分階段：

| 階段 | 做什麼 |
|---|---|
| Phase 0 智慧偵測 | 自動判斷專案語言、框架、測試工具、資料庫 |
| Phase 1 Docs | 建立 `CLAUDE.md` 與 `docs/` 文件 |
| Phase 1.5 settings.json | 設定沙盒與基礎權限（已存在則**合併**不覆蓋） |
| Phase 2 Rules | 可選：API、資料庫、測試、前端、Git Commit、安全性規則 |
| Phase 3 Hooks | 可選：敏感檔案保護、自動格式化、自動跑測試、完成通知… |
| Phase 4 Agents | 可選：程式碼審查、測試執行、除錯、文件撰寫、安全審計… |
| Phase 5 摘要 | 列出建了哪些檔案、下一步建議 |

設計原則：**偵測後讓你確認再建立；不覆蓋已存在檔案；合併而非取代。**
小提醒：開始前建議切到 **Sonnet 模型**，可以省 token。

---

## 🎯 新手行動清單

- [ ] 安裝 Claude Code，在一個空資料夾打 `claude` 試試看
- [ ] 練習用 **Plan Mode**（`Shift+Tab` 可切換模式）：請它「規劃」一個小工具但不要動手
- [ ] 執行 `/init` 產生 CLAUDE.md，再手動刪減成簡短版
- [ ] 建立 `.claude/settings.json`，至少加上 `deny` 的四條危險指令
- [ ] 試用一次 SDD：先寫「User Story + 驗收標準」，再讓 AI 實作

---

## 📖 名詞小字典（給完全新手）

| 名詞 | 白話解釋 |
|---|---|
| **終端機 / CLI** | 用打字下指令的視窗（黑底白字）。CLI = Command Line Interface |
| **前端** | 使用者「看得到、點得到」的網頁畫面 |
| **後端** | 使用者看不到的幕後：處理資料、帳號登入、連資料庫 |
| **API** | 前後端或程式之間「溝通的窗口」，像餐廳的點餐櫃台 |
| **專案 / repo** | 一個放著所有程式碼與文件的資料夾（repo = repository 儲存庫） |
| **Git / commit** | 記錄修改歷史的工具；commit = 存一個版本快照 |
| **npm** | 安裝別人寫好的程式套件的工具（像程式界的 App Store） |
| **Token** | AI 計算「文字量」的單位，也是計費與記憶上限的單位 |
| **Context（上下文）** | AI 目前「記得」的對話與資料；塞太滿會變笨或失憶 |
| **Markdown（.md）** | 用簡單符號排版的純文字格式 |
| **JSON** | 一種資料格式，用 `{ "名稱": "值" }` 記錄設定 |
| **Plan Mode** | Claude 只想不做的模式 |
| **Hooks** | 「當某事件發生時，自動執行某指令」的機制 |
| **Skill** | 教 Claude 做某件事的「操作手冊」 |
| **EPERM** | 權限不足，被系統擋下的錯誤 |
