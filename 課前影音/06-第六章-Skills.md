# 第六章  Skills
[課程講義](https://liberating-turtle-5a2.notion.site/Skill-3636a246851880598e7de66c914006c7?source=copy_link)
[← 回到目錄](../README.md)

> 📌 本篇為「沒學過前後端、沒用過 AI 工具」的人整理。不懂的詞請看文末「名詞小字典」。

---

## 一句話總結

**Skill = 一本「操作手冊」資料夾**。把某類工作該怎麼做、要遵守哪些規則寫下來，AI 在需要的時候自動翻開來照著做。
同一件事要重複做、或需要特定領域的專業知識，就適合做成 Skill。

> 📖 比喻：新員工手冊。公司有「報帳 SOP」、「客訴處理 SOP」，員工遇到對應狀況就去翻對應那一本，不需要每次靠記憶或重新教。

官方範例庫：[anthropics/skills](https://github.com/anthropics/skills/tree/main/skills)

---

## 1. 什麼是 Skill？

### 1-1. 核心概念
1. Skill 是**一個資料夾**，裡面放一份 **`SKILL.md`**，記錄特定任務怎麼做、有哪些規則
2. AI 接到請求時，會**自動掃描每個 Skill 的描述**，判斷要不要載入
3. 載入後，AI 就照 Skill 裡的**步驟、規範、附帶腳本**完成任務

### 1-2. 示範：frontend-design Skill
提示詞：
```
我需要請你協助設計一個個人履歷的頁面，使用 frontend design skill
內容請使用中文，求職方向偏向軟體開發者，並以網站前後端開發為主。
盡可能使用單一 HTML 完成
```
> 💡 常用招式：直接說「**請使用 xxxx skill**」就能明確調用。

### 1-3. 什麼時候該用？
| 類型 | 例子 |
|---|---|
| 偏好／輸出型 | 撰寫貼文、產生報表、套用設計規範 |
| 知識型 | API 規格、架構與設定檔（如金流 Skill） |
| 流程型 | 講師的「改作業流程」 |

---

## 2. Claude Code vs Codex CLI 的差異

### 2-1. 放哪裡？

| 角色 | Claude Code | Codex CLI |
|---|---|---|
| 系統內建 | Bundled（如 `/debug`、`/simplify`） | System（如 `skill-creator`、`plan`） |
| 組織管理 | Enterprise（managed settings） | Admin：`/etc/codex/skills/` |
| **個人** | `~/.claude/skills/` | `~/.agents/skills/` |
| **專案** | `.claude/skills/` | `.agents/skills/`（從目前位置往上掃到專案根目錄） |
| 套件分發 | Plugin（用 `plugin:skill-name` 避免撞名） | Plugin（打包後裝到上述某層） |
| 優先順序（高→低） | Enterprise > Personal > Project | System > Admin > User > Repository |
| 同名衝突 | 高優先級覆蓋低優先級 | **不覆蓋也不合併**，可能同時出現在選單 |

### 2-2. 呼叫方式
| | Claude Code | Codex CLI |
|---|---|---|
| 明確呼叫 | `/skill-name` | `$skill-name` |
| 自動觸發依據 | `description` 欄位 | `description` 欄位 |

### 2-3. Frontmatter（SKILL.md 最上方的設定欄位）

> **Frontmatter** = 檔案最上方用 `---` 包起來的設定區。**必填只有 `name` 與 `description`**。

| 欄位 | Claude Code | Codex | 用途 |
|---|---|---|---|
| `name` | ✅ | ✅ | Skill 名稱 |
| `description` | ✅ | ✅ | **判斷何時使用**（最關鍵） |
| `when_to_use` | ✅ | — | 補充觸發情境 |
| `argument-hint` / `arguments` | ✅ | — | 參數提示／命名參數 |
| `allowed-tools` | ✅ | — | 預先允許特定工具 |
| `disable-model-invocation` | ✅ | ❌（改用 openai.yaml） | 禁止 AI 自動觸發，只能手動 |
| `user-invocable` | ✅ | — | 是否出現在手動呼叫選單 |
| `model` / `effort` | ✅ | — | 指定模型／推理深度 |
| `context` / `agent` | ✅ | — | 用子代理隔離執行／指定哪個子代理 |
| `hooks` / `shell` | ✅ | — | 生命週期 hook／指定 bash 或 powershell |
| `license` / `compatibility` | 開放標準欄位 | | 授權／相容性宣告 |

Codex 預設欄位較少，但可用 **`agents/openai.yaml`** 擴充（顯示名稱、圖示、品牌色、預設提示、是否允許自動觸發、工具依賴如 MCP）：

```yaml
interface:
  display_name: "Frontend Review"
  short_description: "Review frontend code for structure, CSS, accessibility, and UI consistency."
  brand_color: "#42B883"
  default_prompt: "Review the current frontend changes using this skill."
policy:
  allow_implicit_invocation: true     # false = 不自動觸發，只能用 $skill 手動叫
dependencies:
  tools:
    - type: "mcp"
      value: "openaiDeveloperDocs"
```

---

## 3. Skill 的結構與生命週期

### 3-1. 資料夾結構
```
my-skill/
├── SKILL.md          # 必填：name、description ＋ 指示內容
├── scripts/          # 選用：可執行腳本（python/bash/node）
├── references/       # 選用：較長的參考文件、規範、API 文件
├── assets/           # 選用：模板、圖片、字型、範例檔
└── agents/openai.yaml# 選用：外觀與依賴（Codex 用）
```

| 資料夾 | 什麼時候加 |
|---|---|
| `scripts/` | 同一段程式碼 AI 每次都重寫 → 包成腳本更穩、更省 token |
| `references/` | 內容太多塞不進 SKILL.md → **分檔讓 AI 按需載入** |
| `assets/` | 輸出時要複製進成品的素材（模板、Logo、字型） |

### 3-2. 最小可用的 SKILL.md
```markdown
---
name: my-skill
description: 描述這個 skill 做什麼，以及什麼時候應該被觸發
---
# 這裡開始寫 Skill 的指示內容
```

### 3-3. 生命週期（三階段）
| 階段 | 發生什麼 |
|---|---|
| **Discovery 發現** | 啟動時，AI **只載入每個 Skill 的名稱與描述**（很省空間） |
| **Activation 啟用** | 任務符合描述時，才讀入**完整 SKILL.md** |
| **Execution 執行** | 照指示完成任務，必要時跑腳本或載入引用檔 |

> 💡 這就是為什麼 `description` 要寫得精準：**它是 AI 判斷「要不要翻開這本手冊」的唯一依據。**

---

## 4. 範例：git-commit Skill

目標：幫你寫「有 emoji、繁體中文、依規模選模板」的 commit 訊息。

**重點設計：**
- `description` 同時寫了「做什麼」與「**什麼時候觸發**」（要求 commit、整理變更紀錄…）
- 流程：① 檢查 staged 變更（`git status`、`git diff --staged`；沒有 staged 就**停下來問**，不擅自 `git add`）→ ② 判斷類型（feat/fix/docs…）與規模 → ③ 套用模板 → ④ 顯示給使用者確認再 commit

| Emoji | Type | 場景 |
|---|---|---|
| ✨ | feat | 新功能 |
| 🐛 | fix | 修 bug |
| 📝 | docs | 文件 |
| ♻️ | refactor | 重構 |
| 🎨 | style | 格式命名 |
| ⚡ | perf | 效能 |
| ✅ | test | 測試 |
| 🔧 | chore | 設定、相依套件 |
| 🔥 | remove | 刪除 |
| 🚀 | deploy | 部署 |

| 規模 | 判斷 | 模板 |
|---|---|---|
| 小型 | 1–2 個檔案 | A：單行 |
| 中型 | 3–5 個檔案 | B：列點 |
| 大型 | 6 個以上或跨模組 | C：主要變更／影響範圍／注意事項 |

### 進階版：拆成 references
```
git-commit/
├── SKILL.md
└── references/
    ├── emoji-types.md
    ├── template-small.md
    ├── template-medium.md
    └── template-large.md
```
SKILL.md 只留流程，並寫「**只載入對應規模的那一個模板檔，不要全部讀取**」→ **省 token**（呼應「生命週期」的按需載入）。

---

## 5. 分享與管理 Skill

| 想要的效果 | 放哪裡 |
|---|---|
| 自己常用、所有專案都要 | **User 層級**：`~/.claude/skills/`（Claude）、`~/.agents/skills/`（Codex） |
| 團隊統一規範、跟著專案走 | **專案層級**：`.claude/skills/`、`.agents/skills/`（同事 clone 就自動載入） |
| 公開分享、版本控管、跨機器同步 | **GitHub** |

- **GitHub 版**：建議補上 `README.md`。別人 `git pull` 就能拿到最新版。範例：[綠界金流 Skill](https://github.com/ECPay/ecpay-api-skill)
- 通用、跨專案的（git commit、frontend design、個人習慣）放 User；只跟這個專案流程有關的放 Project

### Skills Marketplace（**非官方**）：[SkillsMP](https://skillsmp.com/)
- 它是自動索引網站：爬 GitHub 上公開的 `SKILL.md`、過濾掉 star 不到 2 的、整理成可搜尋目錄
- ⚠️ **品質參差不齊**。SkillsMP 自己也說「社群 Skill 要像開源程式碼一樣，使用前先檢查」
- 價值在「**找靈感**」，不是「找答案」
- 🚨 **可能有安全疑慮**：下載前務必自己讀過 `SKILL.md`，**別盲目安裝**

用 `npx skills` 安裝：
```bash
npx skills add <來源> -a <工具>
```
| Flag | 用途 |
|---|---|
| `--list` | 列出 repo 裡所有 skill |
| `--skill <name>` | 指定要裝哪個（`'*'` 代表全部） |
| `--all` | 全部安裝 |
| `-a / --agent` | 指定目標 AI（claude-code、opencode…） |
| `-g` | 安裝到全域 |
| `-y` | 跳過詢問直接執行 |

---

## 6. 實作：用 Swagger API 文件做出自己的 Skill

**情境**：六角學院提供一個練習用的 **TodoList API**（`todolist-api.hexschool.io`，資料每日凌晨 1:15 清除），內含：
- **使用者**：`/users/sign_up` 註冊、`/users/sign_in` 登入（回傳 `token`）、`/users/checkout` 檢查 Token、`/users/sign_out` 登出
- **代辦事項**：`GET/POST /todos/`、`PUT/DELETE /todos/{id}`、`PATCH /todos/{id}/toggle`（切換完成狀態）
- 認證：把 **JWT Token** 放在 `authorization` header

**步驟：**
1. 把 Swagger 文件（openapi.json）餵給 AI，**先討論 Skill 的建立方向**：
   > 請根據附件中的 Swagger API 文件，幫我建立一個 AI Agent Skill。請先閱讀該文件後，與我討論該 Skill 的建立方向。
2. 確認後，下達具體需求：
   > 建立 Skill `hexschool-todolist-api`；目標：讓 AI 開發 TodoList 專案時能快速、正確使用該 API；結構：`SKILL.md`＋`references/api.md`＋`references/examples.md`；SKILL.md 用簡單中文，含用途、Base URL、認證方式、使用者 API、Todo API、常見流程、注意事項；examples 提供 JavaScript fetch 範例；注意 header 放 JWT、登入後保存 token、每日 1:15 資料清除、範例要適合初學者、**不要過度設計、不要 TypeScript、不要額外套件**。

> 🧠 好提示詞的訣竅：**先討論再動手 → 指定資料夾結構 → 寫清楚注意事項與「不要做什麼」。**

---

## 🎯 新手行動清單

- [ ] 在 Claude Code 試用官方 `frontend-design` Skill（說「請使用 frontend design skill」）
- [ ] 在 `~/.claude/skills/git-commit/SKILL.md` 建一個最小 Skill，看 AI 是否自動觸發
- [ ] 練習寫**精準的 `description`**（做什麼＋何時觸發）
- [ ] 把「講過三次以上的指示」整理成自己的 Skill
- [ ] 從 SkillsMP 找靈感，但**一定先讀過內容**再用

---

## 📖 名詞小字典

| 名詞 | 白話解釋 |
|---|---|
| **Skill / SKILL.md** | AI 的操作手冊資料夾／其主檔 |
| **Frontmatter** | 檔案最上方 `---` 包住的設定區 |
| **Description** | Skill 的簡介，也是 AI 判斷是否觸發的依據 |
| **Context** | AI 一次能看的資料量 |
| **Token** | AI 計算文字量與計費單位 |
| **Plugin** | 擴充包（可含 Skill、MCP 等） |
| **API / Swagger / OpenAPI** | 程式溝通的窗口 / API 說明書的格式 |
| **JWT Token** | 登入後拿到的「通行證」字串 |
| **header** | 送出網路請求時附帶的資訊欄位 |
| **fetch** | JavaScript 發送網路請求的寫法 |
| **heredoc** | 在終端機一次輸入多行文字的寫法 |
| **staged** | Git 中「已準備好要 commit」的變更 |
| **npx** | 免安裝直接執行 npm 工具的指令 |
