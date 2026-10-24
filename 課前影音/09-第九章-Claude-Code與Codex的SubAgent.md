# 第九章  Claude Code 與 Codex 的 SubAgent
[課程講義](https://liberating-turtle-5a2.notion.site/Claude-Code-Codex-SubAgent-3ab6a24685188077a911c0c289b1af4e?source=copy_link)
[← 回到目錄](../README.md)

> 📌 本篇為「沒學過前後端、沒用過 AI 工具」的人整理。不懂的詞請看文末「名詞小字典」。
> 範例專案：[2026-ai-adv-subagent-sample](https://github.com/Wcc723/2026-ai-adv-subagent-sample)（注意各段落對應的**分支**）
> 想看直播的延伸內容，請見「直播錄影筆記／第四場：SubAgents 與外部服務整合」。

---

## 一句話總結

**SubAgent（子代理）= 主 AI 派出去做某件事的「工讀生」**。它有自己獨立的記憶空間，做完只把「摘要與證據」交回來，**不把一堆過程塞進你和主 AI 的對話**。

> 🧑‍💼 比喻：你（老闆）→ 主 Agent（接洽窗口）→ SubAgent（工讀生）。
> 工讀生去翻檔案、跑測試，翻了一大堆只回報「結論」，你的桌面（Context）就不會被雜物塞滿。

---

## 1. 為什麼要用 SubAgent？

### 核心觀念
1. 把**探索、測試輸出、Log、大量搜尋結果**隔離在獨立 Context，降低主對話的「脈絡污染」
2. **同時處理彼此獨立的任務**，加速完成
3. 讓不同 Agent 專注在**明確的工作邊界**，最後只回傳**摘要與證據**

> ⚠️ SubAgent 會額外使用模型與工具，所以它降低的是「**主對話的噪音**」，**不代表總 Token 用量會減少**（甚至可能更多）。

### 第一個示範：不定義 Agent，直接派工
沒有 `.claude/agents/` 或 `.codex/agents/` 的情況下，直接要求派出：
```
請派出兩個 SubAgents：（不使用現成的 Agent 設定檔）
1. 檢查 API routes，整理可能的輸入驗證問題。
2. 檢查現有 tests，整理尚未覆蓋的情境。
兩者都只讀、不修改檔案。等待兩者完成後，再合併成一份摘要。
```
> 🎯 練習重點：**說清楚任務邊界、是否唯讀、回報格式、等待條件。**

### 什麼時候適合／不適合？
| ✅ 適合 | ❌ 不適合 |
|---|---|
| 工作彼此獨立，可平行處理 | 任務很小，主對話幾步就能完成 |
| 中間過程會產生大量、但不需留在主對話的內容 | 多個 Agent 必須頻繁**修改同一批檔案**（會打架） |
| 任務能明確交代完成條件並回傳摘要 | |

---

## 2. Claude Code 與 Codex 如何定義「自訂 SubAgent」

### 共同骨架
- **主 Agent**：保存需求、限制、最終決策
- **SubAgent**：拿到一段明確任務，在**獨立 Context** 中使用模型與工具
- 中間的搜尋、Log、測試輸出**留在 SubAgent**
- 完成後**只回傳摘要、證據與驗證結果**

### 差異對照

| 項目 | Claude Code | Codex |
|---|---|---|
| 角色檔格式 | **Markdown ＋ YAML frontmatter**；本文就是 Agent 的系統提示 | **TOML**；一層可繼承的 Codex 設定 |
| 位置 | `.claude/agents/`、`~/.claude/agents/` | `.codex/agents/`、`~/.codex/agents/` |
| 能力控制 | `tools`、`disallowedTools`、`permissionMode`、hooks、memory | 一般設定鍵：`sandbox_mode`、模型、Skills、MCP（父層**即時**權限仍優先） |
| 觸發方式 | 自動委派、自然語言、@mention、`--agent`、agent setting | 直接要求委派，或由 `AGENTS.md`／Skill 指示 |
| 外部資源 | frontmatter 直接寫 `skills`、`mcpServers` | 套用 `skills.config`、`mcp_servers` |
| 查看狀態 | `/tasks`、Task panel、個別 Transcript | CLI 輸入 `/agent` |
| 並行數控制 | 由 Session 與背景機制管理 | `[agents] max_threads` |

### 範例：唯讀的 code-reviewer

**Claude Code（`.claude/agents/code-reviewer.md`）：**
```markdown
---
name: code-reviewer
description: 審查這個 To-Do 專案的程式碼變更或指定檔案，找出 bug、安全性與風格問題並提出修正建議。當使用者要求「review」「幫我看這段程式」時使用。唯讀，不會修改任何檔案。
tools: Read, Grep, Glob, Bash
disallowedTools: Write, Edit
model: sonnet
permissionMode: plan
---
你是這個 To-Do 專案的程式碼審查者。
- 只進行唯讀檢查，不修改任何檔案。
- 優先檢查目前的 Git diff；若使用者指定檔案，則檢查指定範圍。
- 依嚴重度列出問題，附上檔案位置、原因與最小修正建議。
- 如果沒有可驗證的問題，明確回報未發現問題。
```
**Codex（`.codex/agents/code-reviewer.toml`）：**
```toml
name = "code-reviewer"
description = "審查這個 To-Do 專案的程式碼變更或指定檔案……唯讀，不會修改任何檔案。"
model = "gpt-5.6"
model_reasoning_effort = "medium"
sandbox_mode = "read-only"
developer_instructions = """
你是這個 To-Do 專案的程式碼審查者。
- 只進行唯讀檢查，不修改任何檔案。
……
"""
```
> 重點：**`description` 要寫清楚「何時使用」**，AI 靠它判斷要不要派這個角色。

---

## 3. 運行 Claude Code 自訂 SubAgent

### 設定位置
| 範圍 | 位置 |
|---|---|
| 專案共用 | `.claude/agents/*.md` |
| 個人共用 | `~/.claude/agents/*.md` |
| 單次 Session | 啟動時 `claude --agents '<JSON>'`（不寫入磁碟） |

### frontmatter 欄位怎麼讀
| 類別 | 欄位 |
|---|---|
| **必填** | `name`、`description` |
| 行為 | Markdown 本文＝系統提示 |
| 工具 | `tools`（允許）、`disallowedTools`（禁止） |
| 權限 | `permissionMode` |
| 模型 | `model`、`effort` |
| 執行 | `maxTurns`、`background`、`isolation` |
| 外部資源 | `skills`、`mcpServers` |
| 其他 | `hooks`、`memory`、`color`、`initialPrompt` |

### 範例角色（分支 `feature/subagents`）
| 角色 | 任務 |
|---|---|
| **code-reviewer** | 掃描 Git diff，回報問題位置、證據、修正建議，**不直接改檔** |
| **test-writer** | 讀既有慣例，補齊正常／錯誤／邊界情境，再執行測試 |
| **feature-builder** | 先探索影響範圍，再修改指定模組並完成驗證 |

### 五種呼叫方式
| 方式 | 說明 | 範例 |
|---|---|---|
| 自動委派 | Claude 依任務與 `description` 自行判斷 | 把 description 寫清楚 |
| 自然語言 | 建議 Claude 用指定 Agent（仍由它判斷） | 「使用 code-reviewer 檢查目前的 Git diff」 |
| **@mention** | **保證**指定 Agent 執行這一次 | `@code-reviewer 檢查 auth 模組` |
| `--agent` | **整個 Session** 都套用該 Agent 的提示、模型、工具限制 | `claude --agent code-reviewer` |
| agent setting | 設為專案預設角色 | `.claude/settings.json` 寫 `"agent": "code-reviewer"` |

---

## 4. SubAgent 混用外部資源（Skill、MCP）

### Skill
- 放在 `.claude/skills/<名稱>/SKILL.md` 或 `~/.claude/skills/<名稱>/SKILL.md`
- 想讓 Agent **啟動就載入完整 Skill** → frontmatter 寫 `skills: - api-smoke-test`（預載清單，適合每次都必須遵循的流程）
- 沒預載的 Skill，Agent 需要時仍可自己呼叫

**範例（分支 `feature/external-resources`）：**
> 派一個 smoke-tester，並採用背景運行，對 `localhost:3000` 的 To-Do API 做 smoke 測試，回報每個端點的 HTTP 狀態碼與結果。只讀、不要改檔。

> **Smoke 測試（冒煙測試）** = 快速檢查「主要功能有沒有冒煙（壞掉）」的簡單測試。

### MCP
可使用全域或專案內的 MCP，並透過 SubAgent 去調用。例：`notion-api-writer`
```yaml
name: notion-api-writer
description: 讀取目前分支的 API route 內容，透過官方 Notion 連接器把整理好的 API 文件寫入指定的 Notion 頁面。本機檔案唯讀，只對指定 Notion 頁面寫入。
tools: Read, Grep, Glob, mcp__claude_ai_Notion__notion-fetch, mcp__claude_ai_Notion__notion-search, mcp__claude_ai_Notion__notion-update-page
model: sonnet
```
- `tools` 裡可直接寫 MCP 工具名稱（格式 `mcp__伺服器__工具`）
- 工具清單可在 `/mcp` 找到指定 server → **View tools** 查看；了解後可直接請 AI 撰寫設定檔
- 提示範例：「@notion-api-writer 讀取目前分支的 API……整理成 API 文件插入這個 Notion 頁面。**只插入、不要覆蓋既有內容**，完成後回報寫入的端點與連結。」

---

## 5. SubAgent、Skill、MCP 怎麼選？

| 項目 | 解決的問題 | 比喻 |
|---|---|---|
| **Skill** | 保存可重用的知識、步驟、判斷規則 | 工作 SOP／操作手冊 |
| **MCP** | 連接瀏覽器、外部服務、資料庫等 | 外部設備與資料來源 |
| **SubAgent** | 用獨立 Context 與工具執行一項工作，回傳結果 | 獨立工作的工讀生 |

| 使用情境 | 建議方式 |
|---|---|
| 一次性的獨立工作 | **直接要求派出 SubAgent**，不必建設定檔 |
| 經常使用相同角色、指令、模型或權限 | 建立 **Custom Agent** |
| 只需重用操作流程、不需獨立 Context | 建立 **Skill** |
| 需存取瀏覽器、資料庫或外部服務 | 設定 **MCP**，再決定由主 Agent 或 SubAgent 使用 |

> **SubAgent 是「執行中的工作者」；Custom Agent 是「可重複使用的角色設定」。**

---

## 6. Claude Code SubAgent 的對話與生命週期

### 前景 vs 背景
| 模式 | 說明 |
|---|---|
| **前景** | 主對話**需要先拿到結果才能繼續**時用 |
| **背景** | 主對話可**繼續做別的事**，完成後收到通知 |

- Claude Code 自 **v2.1.198** 起，預設讓 SubAgent 在**背景**執行（需要結果才能繼續時仍可能前景）
- 角色檔寫 `background: true` 可固定用背景模式

**範例提示：**
> 用背景方式派一個唯讀通用 SubAgent，盤點 `.claude/agents/` 下所有已定義的 Agent，整理成「名稱／用途／工具／權限」清單。只讀、不要改檔。完成後告訴我，我要用 `/tasks` 看執行狀態。

### 如何取得與延續內容
- 完成後，主對話收到**完成通知與最終摘要**
- 用 **`/tasks`** 或 Task panel 開啟該 Agent 的 **Transcript（完整對話紀錄）**
- Transcript 存在：`~/.claude/projects/{project}/{sessionId}/subagents/agent-{agentId}.jsonl`
- 與主對話**分開保存**，**不受主對話壓縮（Compaction）影響**
- 依 `cleanupPeriodDays` 清除，**預設保存 30 天**

---

## 7. 定義 Codex Custom Agents

範例分支：`feature/codex-subagents-config`

### 位置
| 範圍 | 位置 |
|---|---|
| 專案共用 | `.codex/agents/*.toml` |
| 個人共用 | `~/.codex/agents/*.toml` |

### 完整範例（模型、Sandbox、Skill、MCP）
```toml
name = "code-reviewer"
description = "檢查正確性、安全性、行為退化與測試缺口。"
nickname_candidates = ["Atlas", "Delta"]
model = "gpt-5.6"
model_reasoning_effort = "high"
sandbox_mode = "read-only"
developer_instructions = """
只進行唯讀審查，不修改檔案。
依嚴重程度列出問題，附上檔案位置、證據與最小修正建議。
執行工作時使用 code-review Skill；如果沒有問題，明確回報未發現問題。
"""

[[skills.config]]
path = "/absolute/path/to/.agents/skills/code-review/SKILL.md"
enabled = true

[mcp_servers.docs]
url = "https://mcp.example.com/mcp"
enabled = true

[mcp_servers.playwright]
command = "npx"
args = ["-y", "@playwright/mcp@latest"]
enabled = true
```

| 類別 | 欄位 | 用途 |
|---|---|---|
| 必要識別 | `name`、`description`、`developer_instructions` | 身分、適用時機、核心行為 |
| 顯示名稱 | `nickname_candidates` | 多個實例時方便辨識 |
| 模型分工 | `model`、`model_reasoning_effort` | 能力、速度、推理強度 |
| 安全邊界 | `sandbox_mode` | 例如 Reviewer 固定 `read-only` |
| Skills | `[[skills.config]]` | 啟用／停用指定 Skill（必用的仍要寫進指示） |
| MCP | `[mcp_servers.<name>]` | 設定 STDIO 或 HTTP 的 MCP |
| 繼承 | 省略選填欄位 | 繼承父 Session 的設定 |

- 內建角色：`default`、`worker`、`explorer`
- 一次性工作：直接要求派 Agent 即可，**不一定要先建 TOML**

---

## 8. Codex 委派方式

Codex **沒有要求使用特定指令**，直接用提示詞說明角色名稱與工作邊界：
```
請派出三個 Agents 平行檢查及完成任務：
1. explorer：檢查當前專案有包含哪些 SubAgent 可用
2. code-reviewer：檢查正確性與安全性。
3. notion-api-writer：上傳 API 資料至 [特定頁面中]
```
**怎麼看狀態？**
- **Codex App**：從主對話的 SubAgent 活動開啟個別 thread
- **CLI**：用 **`/agent`** 查看、切換進行中或已完成的 Agent threads
- 也可用自然語言：要求回報進度、追加指示、停止某個 Agent、關閉已完成的 thread

---

## 9. 模型與 Reasoning effort 的分工

- **Model**：能力、速度、價格、可用 Context
- **Reasoning effort**：同一模型願意花多少推理（越高越慢、用量越大）
- 預設：先繼承主 Session，再針對高價值角色明確調整

| 工作類型 | Claude Code 建議 | Codex 建議 |
|---|---|---|
| 唯讀探索、大量掃描、資料整理 | 較快模型（如 **Haiku**）、low／medium | `gpt-5.6-terra`、low／medium |
| 大型規劃、複雜 Review、模糊問題 | 較強模型（如 **Opus**）、xhigh（必要時 max） | `gpt-5.6`、high／xhigh |

---

## 10. Claude Code Ultracode（進階）

先理解兩件事：
- 大多數自訂 SubAgent 是**為特定任務而設，不是為了加速**
- SubAgent 之間**很難互相溝通**，導致難以分派工作

**兩種啟動方式：**
| 方式 | 效果 |
|---|---|
| 在單次提示詞開頭放 `ultracode: 開發一個…` | **只讓這一次**工作改用 Dynamic Workflow |
| `/effort ultracode` | Claude 自己判斷每個實質任務是否值得建立 Workflow |

**基礎階段只需理解：**
- **一般 SubAgent**：Claude 在對話回合中決定派工並收集結果
- **Ultracode Workflow**：用**腳本**保存流程、迴圈、分支與中間結果，可擴大到**大量 Agents**
- `/workflows` 可查看 Phase、Agent 數量、Token 與經過時間，也能**暫停或停止**
- ⚠️ 會明顯提高 Token、時間與協調規模，**不適合日常小任務**

---

## 🎯 新手行動清單

- [ ] 先試「**不建 Agent、直接派兩個唯讀 SubAgent**」，體會獨立 Context
- [ ] 建一個唯讀的 `code-reviewer`（Claude 用 `.md`，Codex 用 `.toml`）
- [ ] 練習用 `@code-reviewer` 與自然語言兩種方式呼叫，比較差別
- [ ] 用 `/tasks`（Claude）或 `/agent`（Codex）觀察 SubAgent 狀態
- [ ] 重要提醒：**多個 Agent 不要同時改同一批檔案**
- [ ] Ultracode 先觀察、別拿來做小任務

---

## 📖 名詞小字典

| 名詞 | 白話解釋 |
|---|---|
| **Agent / SubAgent** | 能自己做事的 AI / 被主 AI 派出去做事的子 AI |
| **Context** | AI 一次能看的資料量（桌面大小） |
| **Frontmatter** | 檔案最上方 `---` 包住的設定區 |
| **YAML / TOML** | 兩種設定檔格式 |
| **System prompt / developer_instructions** | 事先交代給 AI 的「角色設定與規則」 |
| **唯讀（read-only）** | 只能看、不能改 |
| **Transcript** | 完整對話紀錄 |
| **Compaction（壓縮）** | 把長對話濃縮成摘要以釋放空間 |
| **Sandbox** | 限制 AI 活動範圍的安全環境 |
| **Reasoning effort** | AI 願意花多少思考深度 |
| **Dynamic Workflow** | 用腳本編排大量 SubAgent 的工作流程 |
| **MCP / Skill** | 連接外部工具的標準 / 可重用的操作手冊 |
| **Git diff** | 本次程式碼「改了哪些地方」的比對 |
