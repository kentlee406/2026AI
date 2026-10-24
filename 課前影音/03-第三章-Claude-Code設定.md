# 第三章  Claude Code 設定
[課程講義](https://liberating-turtle-5a2.notion.site/Claude-Code-3516a246851880918f54ffee7954f661?source=copy_link)
[← 回到目錄](../README.md)

> 📌 本篇為「沒學過前後端、沒用過 Claude」的人整理。不懂的詞請看文末「名詞小字典」。
> 範例專案：[claude-code-sample-folder-2026](https://github.com/Wcc723/claude-code-sample-folder-2026)

---

## 一句話總結

這一章教你**看懂 Claude Code 專案裡那一堆設定檔**：每個檔案管什麼、放在哪、要不要分享給團隊；以及最重要的 **`settings.json`** 怎麼寫（模型、權限、沙盒）。

> 🏢 比喻：把專案想成一間公司
> - **`CLAUDE.md`** = 員工手冊（AI 每天上班先讀）
> - **`settings.json`** = 公司規章（誰能做什麼，全公司共用）
> - **`settings.local.json`** = 個人置物櫃的私人規定
> - **`~/.claude.json`** = 你的個人身分證與使用紀錄（絕不外借）

---

## 1. 認識 Claude Code 的專案資料夾

```
claude-code-folders/
├── CLAUDE.md                  # 專案主指南（自動載入 Context）
├── .gitignore                 # 忽略本地/個人設定
├── .mcp.json                  # 專案層級 MCP 伺服器設定（連外部工具用）
├── .claude/                   # Claude Code 所有設定的根目錄
│   ├── settings.json          # 團隊共享設定（提交 Git）
│   ├── settings.local.json    # 個人本地設定（不提交）
│   ├── agents/hello-agent.md  # 子代理（SubAgent）定義
│   ├── commands/hello.md      # 自訂斜線指令
│   ├── skills/greet/SKILL.md  # Skill（操作手冊）
│   ├── hooks/session-start.sh # Hook（事件觸發的腳本）
│   └── rules/src-convention.md# 路徑限定規則
├── src/                       # 專案程式碼
└── docs/                      # 專案文件
```

| 項目 | 白話說明 |
|---|---|
| `CLAUDE.md` | 每次對話自動載入的「專案記憶」 |
| `.mcp.json` | 這個專案要連哪些 MCP（外部工具），見第七章 |
| `agents/` | 自訂 SubAgent 的角色設定，見第九章 |
| `commands/` | 自己做的 `/指令` |
| `skills/` | 可重複使用的操作手冊，見第六章 |
| `hooks/` | 「當某事件發生，就自動執行某腳本」 |
| `rules/` | 只在特定路徑才生效的規則（例如只管 `src/` 的程式風格） |

---

## 2. 兩種設定檔：狀態 vs 規則

| 面向 | `~/.claude.json` | `settings.json`（四層 scope） |
|---|---|---|
| 本質 | **個人狀態檔** | **規則與政策檔** |
| 存什麼 | 你「是誰」、用過什麼、偏好什麼（含登入認證、UI 偏好、信任的工具、快取） | 系統「該怎麼做」、能做什麼、不能做什麼（權限、hooks、團隊規範） |
| 可以分享嗎 | **絕對不能**（含個資與 token） | Project 層可以，會進 Git |
| 怎麼修改 | 主要靠 `/config`，Claude 自動寫入 | 手動編輯 JSON |
| 換電腦 | 不建議（綁機器綁帳號） | 建議，團隊複製即用 |

> `~` 代表你的「使用者家目錄」（Windows 是 `C:\Users\你的名字`）。

### settings.json 的四個層級（優先順序由高到低）

| 順序 | 層級 | 路徑 | 說明 | 進 Git？ |
|---|---|---|---|---|
| 1 | **Managed（受管）** | `managed-settings.json` | 組織強制規範，**不可覆蓋** | N/A |
| 2 | **Local（本機）** | `.claude/settings.local.json` | 個人對該專案的覆蓋 | ❌ |
| 3 | **Project（專案）** | `.claude/settings.json` | 團隊共享規則 | ✅ |
| 4 | **User（使用者）** | `~/.claude/settings.json` | 跨專案的個人設定 | ❌ |

---

## 3. settings.json 常用設定

建議第一行加上 schema，編輯器就能**自動完成與檢查錯字**：

```json
{ "$schema": "https://json.schemastore.org/claude-code-settings.json" }
```

### 3-1. 模型與推理
| Key | 說明 | 重要度 |
|---|---|---|
| `model` | 覆蓋預設模型（如 `claude-sonnet-4-6`） | ⭐必學：影響品質與成本 |
| `effortLevel` | 推理深度；`high` 適合複雜重構，`low` 適合簡單任務 | ⭐必學 |
| `alwaysThinkingEnabled` | 預設開啟延伸思考 | 想看 Claude 推理過程時開 |

同一個設定，有多種修改方式：

| 設定 | settings.json | 斜線指令 | 啟動參數 |
|---|---|---|---|
| 模型 | 可寫入 | `/model` | `claude --model opus` |
| 推理深度 | 可寫入 | `/effort` | `claude --effort high` |

### 3-2. 權限
| Key | 說明 | 重要度 |
|---|---|---|
| `permissions.allow` | 允許自動執行（如 `Bash(npm run test *)`） | ⭐必學：減少重複確認 |
| `permissions.deny` | 禁止存取（如 `Read(./.env)`） | ⭐必學：保護機敏檔案 |
| `permissions.ask` | 必須手動確認 | 介於全開和全擋之間 |
| `defaultMode` | 預設模式：`default` / `acceptEdits` / `plan` / `auto` | auto 可大幅減少互動 |
| `additionalDirectories` | 額外的工作目錄 | 多專案、monorepo 常用 |

### 3-3. 語言與輸出
| Key | 說明 |
|---|---|
| `language` | Claude 回應語言（非英語使用者建議設，如「繁體中文」） |
| `outputStyle` | 輸出風格：Concise（簡潔）/ Explanatory（解說）/ Pedagogical（教學）/ 自訂。**學習時建議 Explanatory** |

### 3-4. Git 署名
| Key | 說明 |
|---|---|
| `attribution.commit` | 自訂 commit 署名；空字串＝隱藏 |
| `includeGitInstructions` | 是否注入 git 指令說明（有自己的 git 流程時可關） |

預設 commit 會帶 `Generated with Claude Code`。想隱藏：
```json
{ "attribution": { "commit": "", "pr": "" } }
```

### 3-5. Sandbox（沙箱）
| Key | 說明 |
|---|---|
| `sandbox.enabled` | 啟用 Bash 沙箱隔離 |
| `sandbox.autoAllowBashIfSandboxed` | 沙箱內的 Bash 自動核准 |
| `sandbox.network.allowedDomains` | 沙箱內允許連的網域白名單 |
| `sandbox.excludedCommands` | 不進沙箱的指令（例如 docker） |

---

## 4. 權限系統深入

### 4-1. 內建工具 vs Bash 指令
- **內建工具**＝Claude Code「**自帶的手**」：`Read`、`Edit`、`Write`、`WebFetch`、`Agent`
- **Bash 指令**＝Claude Code「**借別人的手**」：`npm`、`git`、`node` 這些要經由 Bash 工具執行，所以要寫成 `Bash(指令)`

| 工具 | 允許全部 | 限縮範例 | 說明 |
|---|---|---|---|
| Read | `Read` | `Read(src/**)` | 讀檔，預設不需授權 |
| Edit | `Edit` | `Edit(/docs/**)` | 編輯既有檔案 |
| Write | `Write` | `Write(src/**)` | 建立／覆寫檔案 |
| WebFetch | `WebFetch` | `WebFetch(domain:example.com)` | 抓網頁，用 `domain:` 限定網域 |
| Agent | `Agent` | `Agent(Explore)` | 控制可用的子代理 |
| MCP | `mcp__伺服器名稱` | `mcp__puppeteer__puppeteer_navigate` | 格式 `mcp__伺服器__工具` |
| Bash | `Bash` | `Bash(npm *)`、`Bash(git *)` | 寫 `Bash` 等於開放**所有** shell 指令 |

> 路徑寫法：`*` 只匹配**單層**；`**` 匹配**所有子資料夾**（遵循 gitignore 規則）。

### 4-2. Edit 與 Write 的差別

| 面向 | Edit | Write |
|---|---|---|
| 動作 | 在既有檔案中**替換特定字串** | **建立新檔**或**整個覆蓋** |
| 前提 | 檔案必須存在且先 Read 過 | 若檔案存在也要先 Read，但會整個蓋掉 |
| 風險 | 較低（只改指定片段） | **較高**（可能覆蓋你沒預期的內容） |
| 用途 | 修 bug、改變數名 | 建新檔、完全重寫 |

### 4-3. 三種模式的預設行為
| 動作 | Default | Accept Edits | Plan |
|---|---|---|---|
| 讀取檔案 | 自動允許 | 自動允許 | 自動允許 |
| 編輯檔案 | 需要確認 | 自動允許 | **封鎖** |
| 執行 shell 指令 | 大部分需確認 | 大部分需確認 | 大部分需確認 |
| 網路請求 | 需要確認 | 需要確認 | 需要確認 |

> 內建一組**唯讀指令**（`ls`、`cat`、`head`、`tail`、`grep`、`find`、`wc`、`diff`、`stat`、`du`、`cd`、git 唯讀子指令）在所有模式都自動放行；但帶了會寫入或執行的旗標（如 `find -delete`）仍會詢問。

---

## 5. 沙盒：看你的作業系統

| 項目 | 原生 Windows（Git Bash） | WSL 1 | WSL 2 |
|---|---|---|---|
| 沙箱支援 | ❌ 無 | ❌ 無 | ✅ 有（bubblewrap） |
| 跨系統存取速度 | 快 | `/mnt/c/` 下慢 | `/mnt/c/` 下慢，`~/` 下快 |
| 工具相容性 | 部分 shell script 不相容 | 幾乎完全相容 | 幾乎完全相容 |
| 設定複雜度 | 低 | 中 | 中（要裝 bubblewrap + socat） |
| 安全性 | 最低 | 低 | **最高** |

**Windows 用戶若不使用沙盒，建議：**
1. 用 **Docker 容器**，或 VSCode 的 **Dev Container**（官方文件仍建議搭配 WSL2）
2. 用 **permissions 獨立設定**（白名單＋黑名單）：

```json
{
  "permissions": {
    "allow": [
      "Edit(~/.npm/**)", "Read(~/.npm/**)",
      "Bash(npm install *)", "Bash(npm run *)", "Bash(npm test *)", "Bash(npm audit *)",
      "Bash(git status)", "Bash(git add *)", "Bash(git commit *)", "Bash(git checkout *)",
      "Bash(git branch *)", "Bash(git log *)", "Bash(git diff *)", "Bash(git pull *)", "Bash(git fetch *)"
    ],
    "deny": ["Bash(rm -rf *)", "Bash(sudo *)", "Bash(git push *)", "Bash(git reset --hard *)"]
  }
}
```

### 沙盒到底管什麼？
> **Sandbox 只隔離 Bash 與它產生的子程序。** 內建檔案工具（Read／Edit／Write）走「權限系統」，**不經過 Sandbox**。

| 工具類型 | 工作目錄內 | 工作目錄外 |
|---|---|---|
| Read / Grep / Glob | 直接放行 | 有無沙盒都**不會**跳權限提示 |
| Edit / Write | `acceptEdits` 自動放行 | 需先設 `additionalDirectories` |
| Bash（沙盒＋auto-allow） | 自動執行 | **寫入被 `EPERM` 擋**；讀取預設允許；網路需在白名單 |
| Bash（無沙盒） | 需權限 | 需權限（同意後永久記住該指令） |

### 兩層控制的差別
| 設定 | 控制層 | 控制對象 |
|---|---|---|
| `permissions.allow: ["Edit(path)"]` | Claude Code **應用層** | Edit 工具 |
| `permissions.allow: ["Write(path)"]` | 應用層 | Write 工具 |
| `sandbox.filesystem.allowWrite` | **OS 層** | **所有程序**（含 Bash）的寫入，需 `sandbox.enabled: true` |

### 沙盒版的推薦設定
```json
{
  "permissions": {
    "allow": ["Edit(~/.npm/**)", "Write(~/.npm/**)"],
    "deny": ["Bash(rm -rf *)", "Bash(sudo *)", "Bash(git push *)", "Bash(git reset --hard *)"]
  },
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true,
    "network": {
      "allowLocalBinding": true,
      "allowedDomains": ["registry.npmjs.org", "*.npmjs.org", "*.github.com", "github.com", "*.githubusercontent.com"]
    }
  }
}
```
白話：開沙盒、沙盒內指令自動放行、允許本機開發伺服器（`allowLocalBinding`）、只能連 npm 與 GitHub、禁止危險指令。

---

## 🎯 新手行動清單

- [ ] 對照範例專案，認識每個資料夾的用途
- [ ] 在 `.claude/settings.json` 第一行加上 `$schema`
- [ ] 設定 `language` 為「繁體中文」、`outputStyle` 選 Explanatory（學習用）
- [ ] 至少加入 `deny` 的四條危險指令
- [ ] 確認 `.claude/settings.local.json` 已被 `.gitignore`
- [ ] **絕對不要分享 `~/.claude.json`**（內有 token）

---

## 📖 名詞小字典

| 名詞 | 白話解釋 |
|---|---|
| **JSON** | 用 `{ "名稱": "值" }` 記錄設定的資料格式 |
| **Schema** | 描述 JSON「該長什麼樣子」的規格，讓編輯器能提示與檢查 |
| **Scope（層級）** | 設定的作用範圍（個人／專案／組織） |
| **Hook** | 事件觸發的自動腳本 |
| **MCP** | 讓 AI 連接外部工具的標準規格 |
| **SubAgent** | 被主 AI 派出去做事的子 AI |
| **Skill** | 教 AI 做某事的操作手冊 |
| **Dev Container** | 在 Docker 容器裡開發的 VSCode 功能，與本機隔離 |
| **EPERM** | 權限不足被系統擋下的錯誤 |
| **monorepo** | 多個專案放在同一個儲存庫 |
| **OS 層 / 應用層** | 作業系統負責的控制 / 應用程式自己負責的控制 |
