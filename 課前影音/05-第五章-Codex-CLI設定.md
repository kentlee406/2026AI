# 第五章  Codex CLI 設定
[課程講義](https://liberating-turtle-5a2.notion.site/Codex-3516a2468518805997d9e28fe6524f7d?source=copy_link)
[← 回到目錄](../README.md)

> 📌 本篇為「沒學過前後端、沒用過 AI 工具」的人整理。不懂的詞請看文末「名詞小字典」。
> 範例專案：[codex-cli-sample-folder-2026](https://github.com/Wcc723/codex-cli-sample-folder-2026)
> 本章對應 Claude Code 的第三章（設定），建議兩章對照著看。

---

## 一句話總結

這一章教你**看懂 Codex 專案裡的設定檔**，並掌握最重要的兩個開關：
- **`sandbox_mode`（沙箱模式）**：技術上「**能不能做**」
- **`approval_policy`（批准政策）**：做之前「**要不要問你**」

> 🚪 比喻：
> - **sandbox_mode** = 房子的圍牆（AI 的活動範圍）
> - **approval_policy** = 門口的警衛（跨出圍牆時要不要先請示）

---

## 1. 專案裡常見的檔案

| 檔案 | 用途 |
|---|---|
| `AGENTS.md` | 專案層指令檔。Codex 開工前先讀，裡面放團隊慣例、限制、流程 |
| `AGENTS.override.md` | **區域覆寫檔**。同一資料夾有它時，優先於同層 `AGENTS.md`；適合在子資料夾定義更細的規範 |
| `.codex/config.toml` | 專案設定檔：模型、權限、MCP 等。**可多層疊加，越靠近目前工作位置越優先** |
| `.codex/hooks.json` | 事件觸發腳本（工具使用前後、需要權限時、結束時…可跑安全掃描、記錄、收尾驗證）。**實驗功能**，需在 `[features]` 設 `codex_hooks = true` 開啟 |
| `.codex/agents/*.toml` | 自訂 **SubAgent**（子代理）角色，每個檔一種角色（名稱、說明、開發指示，可再加模型、沙箱、Skill、MCP） |
| `.agents/skills/<名稱>/SKILL.md` | 專案 **Skill**（可重複使用的流程）。Codex 先讀摘要，**真正需要時才載入全文** |

```
your-repo/
├── AGENTS.md
├── .codex/
│   ├── config.toml
│   ├── hooks.json
│   └── agents/reviewer.toml
├── .agents/skills/your-skill/SKILL.md
└── services/payments/AGENTS.override.md   # 只管 payments 資料夾的特別規則
```

---

## 2. 設定的層級與方式

### 2-1. 三個層級
| 層級 | 路徑 | 範圍 | 備註 |
|---|---|---|---|
| **Project** | `<repo>/.codex/config.toml`（可多層） | 該專案／子資料夾 | 越近優先 |
| **User** | `~/.codex/config.toml` | 你所有專案 | 常用起點 |
| **System**（Unix） | `/etc/codex/config.toml` | 整台機器 | 優先序最低 |

> ⚠️ 若專案信任等級是 **untrusted**，Codex 會**跳過專案層 `.codex/` 設定**，退回使用者/系統/預設。

### 2-2. 五種設定方式
| 方式 | 範例 | 適合 |
|---|---|---|
| 直接編輯設定檔 | 編輯 `config.toml` | 穩定、可重複、可進版控 |
| 斜線指令 | 對話中切換模型、調權限 | 互動中快速調整（非長期） |
| **啟動旗標** | `--ask-for-approval`、`--sandbox workspace-write`、`--full-auto` | 快速切換安全／自動化模式 |
| **Profile** | `codex --profile fast` | 任務切換（快速 vs 深思） |
| 單次覆寫 | `codex -c key=value` | 一次性實驗 |

**Profile 寫法：**
```toml
# .codex/config.toml
[profiles.fast]
model_reasoning_effort = "low"
[profiles.deep]
model_reasoning_effort = "high"
```
切換：`codex --profile fast` / `codex --profile deep`

---

## 3. TOML 基本寫法（先懂這個再看設定鍵）

```toml
#:schema https://developers.openai.com/codex/config-schema.json   # 加在最前面，編輯器可自動提示

# 1) 基本 key = value（字串、布林、數字）
model = "gpt-5.5"
approval_policy = "on-request"
use_experimental_feature = false

# 2) 陣列
allowed_domains = ["github.com", "docs.python.org"]

# 3) Table（用 [] 分組）
[sandbox_workspace_write]
network_access = false
writable_roots = ["~/.npm"]

# 4) 巢狀 Table
[profiles.full_auto]
sandbox_mode = "workspace-write"
approval_policy = "on-request"
```

**重點規則：**
- 用 `#` 寫註解
- 同一層**不能重複**定義同一個 key
- `[ ]` 是 table；`[a.b]` 是巢狀 table；`{ }` 是 inline table（寫在同一行）

---

## 4. 常用設定鍵

### 4-1. 模型與推理 ⭐
| Key | 說明 | 重要度 |
|---|---|---|
| `model` | 預設模型 | ⭐必學：影響品質、成本、速度 |
| `model_provider` | 模型提供者 | 多提供者才需調整 |
| `model_reasoning_effort` | 推理強度（minimal/low/medium/high/xhigh） | ⭐必學 |
| `plan_mode_reasoning_effort` | 規劃模式的推理強度 | 規劃任務可單獨拉高 |
| `review_model` | `/review` 用的模型 | 了解即可 |

### 4-2. 回應風格
| Key | 說明 |
|---|---|
| `personality` | friendly / pragmatic / none |
| `model_verbosity` | low / medium / high（回答長短） |

### 4-3. Git 與環境
| Key | 說明 |
|---|---|
| `commit_attribution` | commit 共同作者署名；設空字串可停用（有時 Codex 會用其他方式繞過去） |
| `[shell_environment_policy]` | 傳給 shell 的環境變數策略（安全與可重現性） |
| `log_dir` | 本機 log 輸出資料夾 |

### 4-4. 搜尋與外部工具
| Key | 說明 |
|---|---|
| `web_search` | `cached`（預設，用 OpenAI 的索引，不抓即時網頁）／`live`（即時抓取）／`disabled`（關閉） |
| `mcp_servers` | 設定 MCP 外部工具 |

```toml
web_search = "cached"

# MCP 範例：時間伺服器（STDIO）
[mcp_servers.time]
command = "uvx"
args = ["mcp-server-time"]
```

### 4-5. 權限與沙箱 ⭐
| Key | 說明 |
|---|---|
| `approval_policy` | 何時要人工批准：`untrusted` / `on-request` / `never` / `granular` |
| `sandbox_mode` | `read-only`（只讀）/ `workspace-write`（可寫專案）/ `danger-full-access`（完全開放 ⚠️） |
| `default_permissions` | 指定預設權限設定檔（團隊一致化） |

> `workspace-write` 下仍有**受保護路徑**：`.git`、`.agents`、`.codex` **預設唯讀**。

### 4-6. 資料夾與網路 ⭐
| Key | 說明 |
|---|---|
| `sandbox_workspace_write.network_access` | 沙箱內是否允許對外網路（裝套件、抓資源常用） |
| `sandbox_workspace_write.writable_roots` | 額外可寫入的資料夾（擴充邊界） |
| `sandbox_workspace_write.exclude_slash_tmp` | 是否把 `/tmp` 排除出可寫範圍 |
| `sandbox_workspace_write.exclude_tmpdir_env_var` | 是否把 `$TMPDIR` 排除出可寫範圍 |

---

## 5. 權限系統：「能不能做」vs「要不要問」

| 面向 | `approval_policy` | `sandbox_mode` |
|---|---|---|
| 核心角色 | 是否要先詢問批准 | 能力邊界（技術上能不能做） |
| 問題類型 | 這個要不要問人？ | 這個技術上能不能做？ |
| 常見值 | untrusted / on-request / never / granular | read-only / workspace-write / danger-full-access |

### 兩種官方建議組合
| 模式 | 組合 | 適合 | 效果 |
|---|---|---|---|
| **Auto** | `workspace-write` + `on-request`（`--full-auto`） | 有版本控制的資料夾 | 自動讀寫工作區；越界寫入或需網路才問 |
| **Read-only** | `read-only` + `on-request` | 非版控資料夾 | 以閱讀分析為主，修改／執行／網路都受限 |

### 常見動作會怎樣？
| 動作 | workspace 內 | workspace 外 |
|---|---|---|
| Edit（內建編輯） | 可做 | 需升級／批准 |
| `git status` / `git diff` | 可做 | 可能受限 |
| `npm test` | 可做（不需網路時） | 受限 |
| `npm install` | **常因網路而需批准** | 受限 |
| `rm` 刪 workspace 外檔案 | 高風險 | 不可做／需升級 |
| 寫入 `.git`／`.codex`／`.agents` | 預設受保護 | — |

### granular（細項批准）
把「要不要問」拆成多個開關：
```toml
[approval_policy.granular]
sandbox_approval = true       # 需要沙箱升級時：詢問
rules = false                 # 命中規則需互動時：不詢問
mcp_elicitations = true       # MCP 工具需要確認時：詢問
request_permissions = false   # 工具主動要權限時：直接拒絕
skill_approval = false        # Skill 腳本需批准時：直接拒絕
```

### 平台差異
| 平台 | 說明 |
|---|---|
| macOS / Linux / **WSL2** | 同一套模型：`approval_policy` + `sandbox_mode`（WSL2 視為 Linux） |
| **Windows 原生** | 概念相同，另有 `[windows] sandbox = "elevated"`（官方建議，隔離較強）或 `"unelevated"`（fallback，隔離較弱） |
| WSL1 | **僅支援到 Codex 0.114**，0.115 起不再支援 |

---

## 6. Prefix Rules（命令前綴規則）：精細控制特定指令

寫在 `~/.codex/rules/default.rules`，決定「以某前綴開頭的指令」該怎麼處理：

| decision | 效果 |
|---|---|
| `allow` | 直接放行，不問 |
| `prompt` | 每次都先問你 |
| `forbidden` | 直接禁止 |

```python
# 1) 唯讀檢查：直接放行
prefix_rule(
    pattern = ["git", "status"],
    decision = "allow",
    justification = "git status is read-only",
)

# 2) 安裝套件：每次詢問
prefix_rule(
    pattern = ["npm", ["i", "install"]],     # i 或 install 都算
    decision = "prompt",
    justification = "Ask before installing packages",
)

# 3) 危險刪除：直接禁止
prefix_rule(
    pattern = ["rm", "-rf"],
    decision = "forbidden",
    justification = "Do not allow recursive force delete",
)
```

### `match` / `not_match`：規則的內建測試
- `match`：這些指令**應該**命中規則
- `not_match`：這些指令**不應該**命中
```python
prefix_rule(
    pattern = ["npm", ["i", "install"]],
    decision = "prompt",
    match = ["npm i react", "npm install react"],
    not_match = ["npm test", "pnpm install react"],
)
```
**驗證方式：**
```bash
codex execpolicy check --rules .codex/rules/default.rules -- npm install react   # 應命中
codex execpolicy check --rules .codex/rules/default.rules -- npm test            # 不應命中
```
> ⚠️ 修改 `.rules` 後要**重啟 Codex** 才生效。指令是否放行仍主要由 `sandbox_mode` + `approval_policy` 決定。

---

## 🎯 新手行動清單

- [ ] 建立 `<專案>/.codex/config.toml`，先用「**Auto 模式**」：`workspace-write` + `on-request`
- [ ] 在第一行加 `#:schema ...`，讓編輯器幫你檢查
- [ ] 需要 `npm install` 再開 `network_access = true`，並加 `writable_roots = ["~/.npm"]`
- [ ] 用 `prefix_rule` 禁止 `rm -rf`，並用 `codex execpolicy check` 驗證
- [ ] 想快速切換深淺思考，試試 `--profile fast` / `deep`
- [ ] **避免 `danger-full-access` 與 `approval_policy = "never"` 同時開**

---

## 📖 名詞小字典

| 名詞 | 白話解釋 |
|---|---|
| **TOML** | 設定檔格式，寫法像 `名稱 = "值"` |
| **Sandbox / workspace** | 隔離的安全環境 / 你的專案資料夾 |
| **Profile** | 一組設定的「預設組合」，可一鍵切換 |
| **Hook** | 事件觸發的自動腳本 |
| **SubAgent** | 被主 AI 派出去做事的子 AI |
| **Skill** | 可重複使用的操作手冊 |
| **MCP** | 讓 AI 連接外部工具的標準規格 |
| **STDIO** | 程式之間透過標準輸入輸出溝通的方式（本機執行的 MCP 常用） |
| **Prefix（前綴）** | 指令開頭的部分，如 `git status` |
| **版本控制 / Git** | 記錄程式碼修改歷史的工具 |
| **推理強度（reasoning effort）** | AI 想多深：越高越準但越慢越貴 |
