# 第一章  Al Agentic Coding Tool課前知識

[← 回到目錄](../README.md)

> 📌 本篇為「沒學過前後端、沒用過 AI 工具」的人整理。不懂的詞請看文末「名詞小字典」。
> 這是整個課程的**起點**：先認識 AI 開發工具有哪幾種、AI 的基本關鍵字，以及環境（尤其是 Windows）怎麼準備。

---

## 一句話總結

寫程式用的 AI 工具大致分三類：**聊天網頁**、**整合在編輯器裡的 IDE 工具**、以及本課程主角 **命令列（CLI）工具**（Claude Code、Codex）。
CLI 工具上手比較難，但**最自由、最能客製**，也最能「自己動手改你的專案」。

> 🧰 比喻：
> - **對話式 AI** = 打電話問顧問（他看不到你家，只能憑你描述回答）
> - **IDE 整合工具** = 顧問坐在你旁邊看你螢幕，但用的是別人設計好的工具箱
> - **CLI 工具** = 請一位工程師進你家，**可以自己動手**，還能依你的規矩（設定檔）工作

---

## 1. AI 類型的開發工具有哪些

| 類型 | 優點 | 缺點 |
|---|---|---|
| **對話式 AI 介面**（ChatGPT、Claude 網頁版） | 容易使用、容易了解知識 | **無法存取你的程式碼內容** |
| **IDE 類型整合工具**（如 Cursor） | 可讀取專案程式碼、好上手、自動補全程式碼 | 非模型廠商直接推出 |
| **命令列工具**（OpenAI Codex、Anthropic Claude Code、Gemini CLI、GitHub Copilot CLI） | 主流廠商推出，與模型整合度高、**自定義程度高** | 要用指令操作，學習曲線較高 |

> **IDE** = 整合開發環境，就是專門寫程式的編輯器（例如 VS Code）。
> **CLI** = Command Line Interface，在黑底白字的「終端機」裡用打字操作的工具。

### 舉例：IDE 工具 vs CLI 工具
- 用 **Cursor（IDE）**：功能大多內建好，你只能在它提供的介面內操作
- 用 **Claude Code（CLI）**：可以透過設定檔自訂流程，例如：
  - 規定 AI **修改程式前必須先跑測試**
  - **限制它只能改特定資料夾**的檔案
  - 串接外部工具擴充功能
- CLI 給你更多控制權，但也需要更多設定（這就是後面章節在學的）

---

## 2. AI 關鍵字（一定要懂的四個詞）

### Model（模型）
- AI 的「大腦」。不同模型**價格與品質不同**
- 開發過程中，較常使用 **Codex** 系列模型（OpenAI）；Claude 常用 **Sonnet、Opus**

### Token
- **AI 理解文字的單位**，也是計費與記憶上限的單位
- 英文：每個單字約 **1～3 個 Token**；中文：每個字約 **1～2 個 Token**
- 可用 [OpenAI Tokenizer](https://platform.openai.com/tokenizer) 實際試算

### Context（上下文）
| 層面 | 說明 |
|---|---|
| **微觀** | AI 是「**一個字一個字預測下一個字**」，像手機輸入法的自動完成 |
| **宏觀** | 歷史對話的載入（AI 靠「重新讀過前面的對話」來記得你說過什麼） |

**Context 的影響：**
- 你輸入的 Prompt 會影響產出
- 確保文章前後關聯性
- ⚠️ **Context Length 有上限**：每個模型都有記憶力上限（以 Token 計）。超過後模型會開始「**忘記最開始的內容**」，導致回應出錯或偏離主題

**什麼情況會超過？**
- 長時間連續對話
- 複雜的程式碼庫理解
- 外部資源的引用

**超過了怎麼辦？**
| 做法 | 說明 |
|---|---|
| **建立新對話** | 先前對話完全重來 |
| **壓縮上下文** | 分析對話、保留關鍵資訊，產生簡潔摘要。但**精準度仍可能下降** |

### Prompt（提示詞）
- 你對 AI 說的話。重點：**說明清楚「要做什麼」與「不要做什麼」**

---

## 3. AI 服務定價（⚠️ 價格隨時變動，僅供參考）

| | OpenAI Codex | Claude Code | Gemini CLI |
|---|---|---|---|
| 主要模型 | gpt-5.3-codex | Claude Sonnet、Opus | Gemini Flash、Pro |
| 介面 | App（macOS）& CLI | App（macOS）& CLI | 終端機 CLI |
| 基礎付費方案 | **$20/月**（Plus） | **$20/月**（Pro） | **$0**（個人免費） |
| 頂級／重度方案 | $200/月（Pro） | $100–200/月（Max） | 需綁 $20–250 的 Google AI 訂閱 |
| API 計價（每 100 萬 token） | gpt-5.3-codex：Input $1.75／Output $14 | Sonnet 4.6：$3／$15；Opus 4.6：$5／$25 | gemini-3-pro-preview：依用量 $2–4／$12–18 |
| Context Window | 400k | Sonnet 4.6：200k；Opus 4.6：**1M** | 1M |
| 用量重置 | 用完約 **5 小時重置**，另有每週上限 | 同左 | 每日與每分鐘 |

**體感與社群評價：**
- **Codex**：$20 方案效能佳，Token 消耗最佳化，效率據說達對手 2–3 倍；2026 年後評價大幅上升，完成度高、交付品質穩
- **Claude Code**：規劃推理與重構口碑強；但**消耗快**，$20 方案體感不到 1 小時就可能用完，常被抱怨太快撞限制
- **Gemini CLI**：每日 1,000 次請求相當慷慨、超大上下文隨意用；量大方便，但品質波動與繞圈負評存在

> **Input / Output**：你送給 AI 的字 / AI 回你的字，兩者分開計價。
> **API 計價** = 用多少付多少；**訂閱制** = 每月固定費用（有用量上限）。

---

## 4. 常見終端機指令（macOS / Linux / WSL vs Windows PowerShell）

### 快捷鍵
| 說明 | macOS / Linux / WSL | Windows PowerShell |
|---|---|---|
| 自動補全 | `Tab` | `Tab` |
| 叫出上一筆指令 | `↑` | `↑` |
| **中斷執行中的程序** | `Ctrl + C` | `Ctrl + C` |
| 清除畫面 | `Ctrl + L` | `Ctrl + L` |
| 游標到行首／行尾 | `Ctrl + A` / `Ctrl + E` | `Home` / `End` |

### 目錄與檔案操作
| 說明 | macOS / Linux / WSL | Windows PowerShell |
|---|---|---|
| 顯示目前路徑 | `pwd` | `pwd` |
| 列出檔案 | `ls` / `ls -la` | `dir` / `ls` |
| 切換目錄 | `cd my-project` | `cd my-project` |
| 回上一層 | `cd ..` | `cd ..` |
| 建立資料夾 | `mkdir src` | `mkdir src` |
| 建立多層資料夾 | `mkdir -p src/components/ui` | `mkdir src\components\ui` |
| 建立空白檔案 | `touch index.js` | `New-Item index.js -ItemType File` |
| 複製檔案 | `cp file.js backup.js` | `cp file.js backup.js` |
| 複製資料夾 | `cp -r src src-backup` | `Copy-Item src src-backup -Recurse` |
| 移動／重新命名 | `mv old.js new.js` | `mv old.js new.js` |
| 刪除檔案 | `rm file.js` | `rm file.js` |
| **強制刪資料夾** ⚠️ | `rm -rf node_modules` | `rm -Recurse -Force node_modules` |
| 顯示檔案內容 | `cat package.json` | `cat package.json` |
| 搜尋檔案內文字 | `grep -r "TODO" src/` | `Select-String -Path "src\*" -Pattern "TODO"` |

### 系統與環境
| 說明 | macOS / Linux / WSL | Windows PowerShell |
|---|---|---|
| 清除畫面 | `clear` | `cls` |
| 輸出變數值 | `echo $NODE_ENV` | `echo $env:NODE_ENV` |
| 設定環境變數 | `export PORT=3000` | `$env:PORT = "3000"` |
| 終止程序 | `kill -9 <PID>` | `Stop-Process -Id <PID> -Force` |
| 查 port 被誰占用 | `lsof -i :3000` | `netstat -ano \| findstr :3000` |
| 發送 HTTP 請求 | `curl http://localhost:3000` | `curl http://localhost:3000` |

### 路徑寫法差異
| 項目 | macOS / Linux / WSL | Windows |
|---|---|---|
| 分隔符號 | `/` | `\` |
| 範例 | `src/components/Header.js` | `src\components\Header.js` |
| 家目錄 | `~/projects` | `C:\Users\你的名稱\projects` |
| 串接多個指令 | `&&` | `;` |

> 在 Node.js 與 npm 中，兩個平台都可以用 `/` 斜線，不需要特別轉換。
> ⚠️ **`rm -rf` 這類強制刪除指令很危險**，所以後面章節會教你把它放進 AI 的「禁止清單」。

---

## 5. WSL2（Windows Subsystem for Linux 2）

### 5-1. 是什麼？為什麼要裝？
- **WSL2** 是微軟官方工具，讓你在 Windows 裡直接跑**真正的 Linux 環境**
- **為什麼？** 大多數伺服器跑 Linux，但很多人電腦是 Windows，兩邊行為不同 → 常出現「**我電腦上跑得好好的，上線就壞掉**」。WSL2 減少這個落差
- **跟虛擬機的差別**：VirtualBox、VMware 設定複雜、開機慢、佔資源；WSL2 深度整合 Windows，**幾秒就啟動**，且與 Windows 檔案系統可互通
- **用起來**：打開終端機輸入 `wsl` 就進入 Linux 環境；Windows 應用程式照常用，兩邊並存
> 一句話：**不用買新電腦、不用灌雙系統，Windows 同時擁有 Linux 開發環境。**

### 5-2. 原生 Windows vs WSL2

**Claude Code：**
| 項目 | 原生 Windows | WSL2 |
|---|---|---|
| 安裝難度 | 低（裝 Git for Windows 即可） | 中 |
| **Claude Code Sandbox** | ❌ **不支援** | ✅ **支援** |
| 與正式環境一致性 | 差異大 | 高，部署 GCP/AWS 較少意外 |
| Node.js 相容性 | 偶有權限、路徑問題 | 穩定 |
| Docker | 可用但底層仍依賴 WSL2 | 原生支援，效能較佳 |
| 檔案系統效能 | 無額外開銷 | **專案放 Linux 側快，放 Windows 側（`/mnt/c`）慢** |
| 換行符號 | 需注意（CRLF/LF）易踩坑 | 預設 LF，與伺服器一致 |
| VS Code | 直接開啟 | 需裝 **Remote WSL** 擴充 |
| 適合對象 | 初學者、快速上手 | 有實際部署需求的開發者 |

**Codex：**
| 項目 | 原生 Windows | WSL2 |
|---|---|---|
| 官方定位 | 可用，但官方明講屬 **experimental（實驗性）** | **官方更推薦**，文件寫 best Windows experience 是用 WSL workspace |
| 執行 shell | 主要是 PowerShell | Linux shell（bash/zsh） |
| 指令相容 | 容易遇 Unix 指令、引號、路徑差異 | 較符合多數 CLI 工具預期 |
| Sandbox | 有 Windows 原生沙箱，但近期有 approval 等問題回報 | 可用 Linux 型沙箱，資料保護較好、批准請求較少 |

> 💡 **新手建議**：想「快速試用」→ 原生 Windows；想「長期認真開發、要用沙箱」→ **WSL2**。

### 5-3. 安裝 WSL2（步驟）

**① 檢查系統需求**
- Windows 11 或 Windows 10 版本 2004（組建 19041）以上
- **硬體虛擬化**需開啟（BIOS/UEFI 的 Intel VT-x 或 AMD-V）。檢查：工作管理員（`Ctrl+Shift+Esc`）→ 效能 → CPU → 右下「**虛擬化**／模擬」是否**已啟用**

> ⚠️ **調整 BIOS 前請注意**：設定錯誤可能導致電腦無法開機。不確定就請有經驗的人協助，並建議每一步都**請 AI 諮詢**。每款主機板 BIOS 不同。

**（如需開啟虛擬化）進入 BIOS：** 開機時連續按特定鍵——ASUS／Dell／Acer：`F2`；HP：`F10`（或先 `Esc`）；Lenovo：`F2` 或 `Fn+F2`；MSI／多數桌機：`Del`。
找到的選項關鍵字：Intel → `Intel Virtualization Technology`／`VT-x`（建議一併開 `VT-d`）；AMD → `SVM Mode`／`AMD-V`。完成後 **Save & Exit**。

**② 執行安裝指令**：以**系統管理員**開啟 PowerShell，輸入：
```powershell
wsl --install
```
它會自動啟用必要功能、安裝 Linux 核心、預設下載 **Ubuntu**。⚠️ **完成後務必重新啟動電腦**。

**③ 設定 Linux 使用者**：重開機後 Ubuntu 自動開啟（沒開就從開始選單點）。等 1–2 分鐘初始化後：
- `Enter new UNIX username`：輸入用戶名（建議英文小寫）
- `New password`：輸入密碼（**輸入時螢幕不會顯示任何字元**，這是 Linux 安全設計，放心輸入並再確認一次）

**④ 驗證與更新**
```powershell
wsl -l -v                        # 看到 Ubuntu 的 VERSION 為 2 即成功
wsl --set-default Ubuntu         # 預設使用 Ubuntu
```
進 Ubuntu 後更新系統：
```bash
sudo apt update && sudo apt upgrade -y
```

**⑤ 安裝 Node.js（用 nvm）**
Claude Code 需要 Node.js 18+。建議用 **nvm（Node 版本管理工具）** 安裝，避免權限問題：
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
nvm install 25
node -v
```
若出現 `libatomic.so.1: cannot open shared object file`，執行：
```bash
sudo apt update
sudo apt install libatomic1 -y
```

**⑥ Windows 與 Ubuntu 的路徑互通**
| 方向 | 做法 |
|---|---|
| Windows 看 Ubuntu 檔案 | 檔案總管網址列輸入 `\\wsl.localhost\Ubuntu`；個人資料在 `\\wsl.localhost\Ubuntu\home\你的使用者名稱` |
| Ubuntu 看 Windows 檔案 | 掛載在 `/mnt/` 下：C 槽 `/mnt/c/`、D 槽 `/mnt/d/`（例：`cd /mnt/c/Users/你的名稱/Desktop`） |

**⑦ 整合 VS Code**：安裝 **Remote Development／Remote WSL** 擴充套件，即可在 VS Code 直接開 WSL 內的專案。
> 💡 專案請放在 Ubuntu 的家目錄（`~/`），**不要放 `/mnt/c`**，速度差很多。

---

## 6. 安裝 Claude Code 與 Codex

> 此段原筆記留空，下面是常見的安裝方式，**實際指令請以各官方文件為準**（版本與方式可能更新）。

```bash
# Claude Code（需 Node.js）
npm install -g @anthropic-ai/claude-code

# Codex CLI（需 Node.js）
npm install -g @openai/codex
```
安裝後在專案資料夾輸入 `claude` 或 `codex` 即可啟動，第一次會引導你**登入帳號**。

---

## 🎯 新手行動清單

- [ ] 先決定要用哪種方案（看你的預算與使用量；可先從 $20 方案或 Gemini 免費版試起）
- [ ] 熟悉 `pwd`、`ls`、`cd`、`mkdir`、`cat` 五個最基本指令
- [ ] Windows 使用者：檢查虛擬化是否啟用，再用 `wsl --install` 裝 WSL2
- [ ] 在 WSL2 裡用 nvm 安裝 Node.js
- [ ] 記住：Context 有上限，**長對話要壓縮或開新對話**
- [ ] 寫 Prompt 時，**同時說「要做」與「不要做」**

---

## 📖 名詞小字典

| 名詞 | 白話解釋 |
|---|---|
| **CLI / 終端機** | 用打字下指令的工具／視窗 |
| **IDE** | 整合開發環境（寫程式的編輯器） |
| **Model** | AI 的大腦（不同模型能力與價格不同） |
| **Token** | AI 計算文字量與計費的單位 |
| **Context** | AI 目前「記得」的內容量，有上限 |
| **Prompt** | 你對 AI 說的話 |
| **API** | 程式之間溝通的窗口；API 計價＝用多少付多少 |
| **WSL2** | 在 Windows 裡執行 Linux 的微軟官方功能 |
| **BIOS / UEFI** | 電腦開機前最底層的設定系統 |
| **虛擬化** | 讓一台電腦同時跑多個作業系統的硬體功能 |
| **nvm / Node.js** | Node 版本管理工具 / 讓 JavaScript 能在電腦上執行的環境 |
| **sudo** | Linux 中以管理員權限執行指令 |
| **PowerShell** | Windows 的指令視窗 |
| **Sandbox** | 限制 AI 活動範圍的安全隔離環境 |
