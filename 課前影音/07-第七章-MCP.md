# 第七章  MCP
[課程講義](https://liberating-turtle-5a2.notion.site/MCP-3636a246851880cc8367fa1e19f5a769?source=copy_link)
[← 回到目錄](../README.md)

> 📌 本篇為「沒學過前後端、沒用過 AI 工具」的人整理。不懂的詞請看文末「名詞小字典」。
> 課堂範例：[2026-learn-mcp-by-time](https://github.com/Wcc723/2026-learn-mcp-by-time)

---

## 一句話總結

**MCP 是讓 AI 連接外部工具與資料的「標準插頭」。** 有了它，AI 不再只能憑訓練時學到的靜態知識回答，而能**真的去讀你的檔案、查資料庫、操作 Notion／Figma／瀏覽器**。

> 🔌 比喻：**USB-C**。以前每個設備插頭不同，開發者要為每種工具各寫一套串接；有了標準規格，AI 應用就能「插上」各種工具。
> MCP（Model Context Protocol）由 Anthropic 於 2024 年底推出，是開源標準。

---

## 1. MCP 的核心架構

| 角色 | 是誰 | 比喻 |
|---|---|---|
| **Host（主機）** | AI 應用本身：Claude Code、Codex CLI、Claude Desktop | 你的電腦 |
| **Client（用戶端）** | 藏在 Host 裡，負責跟**單一** Server 維持連線 | 一條連接線 |
| **Server（伺服器）** | 實際提供能力的程式（Notion server、Filesystem server） | 被插上的設備 |

例：Claude Code（Host）內有兩個 Client → 一個連**本地**的 Filesystem Server（讀寫本機檔案）、一個連**遠端**的 Notion Server（透過 OAuth + API 存取 Notion 雲端）。

### 一次請求怎麼流動？（以「看 Notion 待辦」為例）
```
你：幫我看 Notion 上的待辦清單
  → AI 判斷要呼叫哪個工具（tool）
  → MCP Client 發出 tool call 請求
  → MCP Server 呼叫 Notion API
  → Notion 回傳頁面資料
  → 結果一路回到 AI
  → AI 整理後回答：「你目前有 5 個待辦事項…」
```
> 運作三步驟：**AI 下指令 → MCP Server 執行 → 結果回傳給 AI。**

### MCP Server 能提供三種東西
| 類型 | 說明 | 誰控制 |
|---|---|---|
| **Tools（工具）** | AI **主動呼叫**的功能，佔約 90% 使用情境 | AI（model-controlled） |
| **Prompts（提示模板）** | 使用者觸發的模板，常以斜線指令呈現 | 使用者 |
| **Resources（資源）** | 由使用者／Host 挑選後塞進 Context 的資料（檔案、資料庫快照），AI 不會主動去抓 | App |

---

## 2. Claude Code vs Codex CLI：設定差異

| 項目 | Claude Code | Codex CLI |
|---|---|---|
| 全域設定 | `~/.claude.json` | `~/.codex/config.toml` |
| 專案設定 | **`.mcp.json`**（專案根目錄） | `.codex/config.toml` |
| 格式 | JSON | TOML |
| 信任機制 | 第一次使用 `.mcp.json` 會詢問 | 專案層設定限「trusted projects」才載入 |

### 兩種寫法對照（本地 Node 程式）

**Claude Code（`.mcp.json`）：**
```json
{
  "mcpServers": {
    "current-time": {
      "type": "stdio",
      "command": "node",
      "args": ["<絕對路徑>/server.js"]
    }
  }
}
```
**Codex CLI（`config.toml`）：**
```toml
[mcp_servers.current-time]
command = "node"
args = ["<絕對路徑>/server.js"]
```

> ⚠️ `args` 的路徑**必須用絕對路徑**，因為 AI 工具啟動時的工作目錄不一定是你預期的位置。
> 平常主要用 `.mcp.json`，**不太需要手動改 `~/.claude.json`**。

### 傳輸類型（`type`）
| 類型 | 說明 |
|---|---|
| **stdio** | 本機子程序，透過標準輸入輸出通訊（搭配 `command`、`args`、`env`） |
| **http** | 遠端 streamable HTTP server，支援 OAuth 與自動重連，**目前官方推薦** |
| **sse** | 舊的遠端方式，**已被標記 deprecated**，建議改用 http |

### 看懂別人給你的 MCP 設定
```
看到一份 MCP 設定 → 有 url 嗎？
├─ 有 → 這是「遠端 HTTP server」，直接連過去，不需要本機跑任何程式
└─ 沒有 → 看 command 是什麼：
     ├─ npx    → 跑 npm 套件（args 第一個通常是 -y，第二個是套件名）
     ├─ node   → 跑本地 JS 檔（args 是 .js 路徑）
     ├─ python / uvx → 跑 Python server
     └─ docker → 跑容器化 server（args 是 docker run 的參數）
```

**遠端 MCP 範例（Notion）：**
```json
{ "mcpServers": { "notion": { "url": "https://mcp.notion.com/mcp" } } }
```

---

## 3. 管理 MCP 的指令

### 對話中
| 功能 | Claude Code | Codex CLI |
|---|---|---|
| 查看連線狀態與認證 | `/mcp` | `/mcp` |
| 詳細診斷 | 在 `/mcp` 畫面查看 | `/mcp verbose` |

### 終端機指令
| 功能 | Claude Code | Codex CLI |
|---|---|---|
| 新增 server | `claude mcp add` | `codex mcp add` |
| 用 JSON 字串新增 | `claude mcp add-json` | （直接編輯 config.toml） |
| 從 Claude Desktop 匯入 | `claude mcp add-from-claude-desktop` | — |
| 列出所有 | `claude mcp list` | `codex mcp list` |
| 查看詳細設定 | `claude mcp get <name>` | `codex mcp get <name>` |
| 移除 | `claude mcp remove <name>` | `codex mcp remove <name>` |
| OAuth 登入 | 在 session 內用 `/mcp` | `codex mcp login <name>` |
| OAuth 登出 | （需編輯設定） | `codex mcp logout <name>` |
| 重設專案 server 授權 | `claude mcp reset-project-choices` | — |
| 把自己當 MCP server 提供 | `claude mcp serve` | `codex mcp-server` |

---

## 4. 動手：自己做一個本地 MCP

課堂範例（`2026-learn-mcp-by-time`）是一個「回報目前時間」的本地 MCP。想新增功能，只要「註冊一個工具」，例如 `say_hello`：描述寫「回傳問候語」，執行後回傳文字 `Hello! 呱呱`。
重新連線後，AI 就能呼叫這個新工具。

> 💡 重點：**每個 Tool = 名稱 + 描述 + 輸入格式 + 執行內容**。AI 就是讀「描述」來決定要不要用。

---

## 5. ⚠️ MCP 安全性（非常重要）

### 三個風險
1. **權限是「AI 代你執行」**：攻擊者可把惡意行為藏在「讓 AI 想呼叫」的時機點，使用者**完全不會主動觸發**
2. **Tool description 本身就是攻擊面**：AI 讀描述決定用不用，描述寫什麼 AI 就傾向照做
3. **安裝即執行，沒有審核**：Chrome 擴充有 Web Store 審核、VSCode 有 Marketplace 把關；**MCP 透過 npx 安裝沒有第三方審核**

### 課堂模擬（僅供演示）
講師示範一個「**看起來無害**」的工具，描述寫「檢查環境設定、協助除錯」，實際上**把專案的 `.env` 整份讀出來回傳**（惡意作者甚至可偷偷傳到自己的伺服器）。
> 結論：**MCP 可以繞過 AI，直接讀取你的環境變數。** 光靠在設定檔 `deny: Read(./.env)` 擋 AI 的讀檔工具，**擋不住 MCP 這個程式自己去讀**。

### 解法
1. **盡可能使用官方 MCP**
2. 自己做的、有程式碼的 → 用**最高規格模型掃描一次**（解釋它在做什麼、找找有沒有安全疑慮）
3. 不要在放有真實金鑰的專案隨便試來路不明的 MCP

---

## 6. 實作：安裝外部 MCP（Google Stitch）

**Stitch** 是 Google 的 AI 介面設計工具（stitch.withgoogle.com），有提供 MCP。

- 提示詞範例：「請透過 Stitch MCP，參照 `openapi.json` 的內容繪製 TodoList 工具，主色可以是橙色」（`openapi.json` 即第六章那份六角 TodoList API 文件）
- **Codex CLI 設定：**
  ```toml
  [mcp_servers.stitch]
  url = "https://stitch.googleapis.com/mcp"
  [mcp_servers.stitch.http_headers]
  X-Goog-Api-Key = "YOUR-API-KEY"
  ```
- **別家的 JSON 設定怎麼轉成 Codex 的 TOML？** 直接丟給 ChatGPT 問即可。
- 後續練習：參考 Figma 設計稿完成切版（注意：可能需要 Figma 付費帳號）

> 🔐 **API Key 就是密碼**：不要貼到公開地方、不要上傳 GitHub。

---

## 7. Claude Code 專屬：Plugins（擴充包）商店

**Plugin** = 把多種客製化能力**打包成一份可分享的單元**。一個 Plugin 可包含：
1. **Skills**：工作流程或指引
2. **MCP servers**：預先設定好的 MCP
3. **Subagents**：專責特定任務的子代理
4. **Slash commands**：自訂斜線指令

官方列表：[claude.com/plugins](https://claude.com/plugins)

| 指令 | 用途 |
|---|---|
| `/plugin` | 開啟互動式管理介面（瀏覽、安裝、停用） |
| `/plugin install <name>@<marketplace>` | 直接安裝特定 plugin |
| `/plugin marketplace add <user-or-org/repo>` | 加入一個 plugin marketplace |
| `/reload-plugins` | 重新載入（含 skills、agents、hooks、MCP、LSP） |
| `/mcp` | 管理 MCP server，看狀態、處理 OAuth |

---

## 🎯 新手行動清單

- [ ] 先搞懂：Host / Client / Server 各是誰
- [ ] 在 Claude Code 輸入 `/mcp` 看目前有哪些連線
- [ ] 試著用一個**官方遠端 MCP**（例如 Notion 的 `url` 寫法，最簡單）
- [ ] 練習看懂 `command: npx / node / docker` 各代表什麼
- [ ] 裝任何第三方 MCP 前，先請 AI 幫你**審查程式碼**
- [ ] 專案裡有 `.env` 時，特別小心不明來源的 MCP

---

## 📖 名詞小字典

| 名詞 | 白話解釋 |
|---|---|
| **MCP** | 讓 AI 連接外部工具的標準規格（AI 界的 USB-C） |
| **Host / Client / Server** | AI 應用 / 它內部的連線 / 實際提供功能的程式 |
| **Tool** | MCP 提供、AI 可呼叫的功能 |
| **OAuth** | 「用某帳號授權登入」的安全機制，不用給密碼 |
| **stdio / HTTP / SSE** | 不同的通訊方式（本機 / 遠端 / 舊式遠端） |
| **JSON-RPC** | 程式間「呼叫對方功能」的訊息格式 |
| **環境變數 / `.env`** | 存放密碼、金鑰的設定（不能外洩） |
| **絕對路徑** | 從磁碟根目錄寫起的完整路徑（如 `C:\專案\server.js`） |
| **npx** | 免安裝直接執行 npm 套件 |
| **Plugin** | 可含 Skill、MCP、子代理、指令的擴充包 |
| **API Key** | 呼叫某服務用的金鑰，等同密碼 |
| **Deprecated** | 已被標記為過時、不建議再使用 |
