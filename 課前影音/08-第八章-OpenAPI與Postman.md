# 第八章  OpenAPI 與 Postman：API 文件、操作、測試一次搞定
[課程講義](https://liberating-turtle-5a2.notion.site/OpenAPI-Postman-3816a24685188028b933e3d8f36142b8?source=copy_link)
[← 回到目錄](../README.md)

> 📌 本篇為「沒學過前後端、沒用過 AI 工具」的人整理。不懂的詞請看文末「名詞小字典」。
> 範例專案：[2026-ai-adv-postman-sample](https://github.com/Wcc723/2026-ai-adv-postman-sample)（⚠️ 注意每個段落使用的**分支**）

---

## 一句話總結

**用一份「API 說明書」（OpenAPI）同時餵給 AI、人類與自動測試工具**：
- AI 只讀說明書就懂 API，不用讀整份程式碼（省 token、少幻覺）
- 人用 **Postman** 點按測試
- 機器用 **Newman** 在終端機／CI 自動跑同一份測試

> 🍽 比喻：餐廳的「**菜單**」。
> - **OpenAPI** = 菜單（寫明有哪些菜、怎麼點、會送上什麼）
> - **Postman** = 服務生模擬客人點餐，一道道試
> - **Newman** = 每天自動幫你把所有菜單試點一遍，不用人在場

---

## 0. 先搞懂：什麼是 API？

- **前端**：使用者看得到的網頁畫面
- **後端**：幕後處理邏輯與資料的程式
- **API**：前端與後端（或程式與程式）溝通的「**點餐窗口**」。例如「取得所有待辦事項」、「新增一筆待辦」，每一種「點法」就是一個 **端點（endpoint）**，長得像 `GET /todos`。

AI 若要幫你串接 API，需要知道：有哪些端點？要送什麼資料？會回什麼？這些資訊整理成標準格式，就是 **OpenAPI**。

---

## 1. 為什麼用 OpenAPI + Postman？

| 痛點 | 解法 |
|---|---|
| AI 讀整份程式碼 → **耗 token、容易產生幻覺** | **OpenAPI**：機器可讀的 API「契約」，AI 只讀契約就懂；強型別也減少幻覺 |
| 測試要手動一個個點 | **Postman**：用契約自動產生測試集，**開發同時把整合測試做好** |

### 核心思想：單一來源（Single Source of Truth）
用 **Zod** 寫**一份 schema**，同時完成三件事：
1. 驗證 request（擋掉壞資料）
2. 推導型別
3. 生成 OpenAPI

→ 改一次，文件、驗證、型別**全部同步**，不會互相打架。

### 整體流程
```
專案程式碼（Zod schema）
   ↓ 生成
OpenAPI 契約 openapi.json ──掛載──> Swagger UI 文件頁
   ↓ 匯入 / 轉換
Postman Collection
   ↓ 自行補上
測試斷言 + 登入串接
   ↓ Collection Runner / Newman
整合測試 + CI
```

---

## 2. 加入 OpenAPI

**參考提示詞：**
> 我要為這個專案加入 OpenAPI 文件，請協助完成整個流程。使用技術：`zod`、`@asteasolutions/zod-to-openapi`、`swagger-parser`、`swagger-ui-express`（Swagger UI 文件頁）。

**AI 會做的五件事：**
1. 安裝 Zod 與 zod-to-openapi，建立 **registry（註冊表）**，並註冊認證方式（Bearer／cookie）
2. 用 Zod 定義各端點 schema，寫 **validate middleware** 取代手刻的 `if` 驗證
3. 用 generator 產出 `openapi.json`，掛 `/openapi.json` 端點與產檔腳本
4. 加 **swagger-parser**，產檔前**驗證規格是否合法**
5. 掛 **Swagger UI** 在 `/api-docs`，方便瀏覽與測試（Swagger UI 不一定要掛在同一個站，也可以是獨立 HTML 頁）

> 若沒看到 `openapi.json`，可在 `package.json` 建立腳本，用指令生成。

### Zod 是什麼？
**Zod** 是 TypeScript／Node.js 的 schema 宣告與驗證工具。一份 `z.object({...})` 同時提供：
- **執行期（runtime）驗證**：API 收到請求時 `.parse()`，擋掉壞資料
- **編譯期型別**：用 `z.infer` 推導，讓 TypeScript 知道通過驗證的資料長什麼樣

> **Middleware（中介層）** = 請求進來、真正處理前的「關卡」，常用來驗證資料或登入狀態。

---

## 3. Postman 匯入與基本操作

**參考提示詞：**
> 請把 `openapi.json` 轉成 Postman Collection，並建立對應的 environment（帶 baseUrl 與帳密變數）。使用技術：`openapi-to-postmanv2`、Postman environment。

**步驟：**
1. 建立新的 **Workspace**（可選個人使用）
2. 由 `openapi.json` 產出 **Collection**（左側 **Import** → 選檔匯入）
3. 熟悉基本操作：
   - 選用 **environment**（⚠️ 位置在左側**下方**）
   - 送出 request、看回應與 Console
   - **cookie jar 會自動保存**登入後的 cookie
4. **每個端點都可以獨立測試**

| 名詞 | 白話 |
|---|---|
| **Collection** | 一整組 API 請求的集合（像資料夾） |
| **Environment** | 一組變數（如 `baseUrl` 網址、帳號密碼），可切換正式／測試環境 |

---

## 4. Collection Runner：一鍵整合測試

**參考提示詞：**
> 請讓整份 Postman Collection 能在 Collection Runner 一鍵跑完並自動驗證：登入串接、每支補斷言。使用技術：Postman test script、Collection Runner。

**兩件事要補：**
1. **登入串接**：在登入 request 的 test script 把回應的 **token 存進環境變數**，後續 request 以 `Authorization: Bearer` 帶上（cookie 版靠 cookie jar，登入一次自動帶）
2. **每支 request 補斷言**：檢查狀態碼、必要欄位，讓結果**可以被驗證**

**操作：** Runner 在畫面**右上角**（很不明顯）→ 選擇要測的項目 → 按下去就跑完。

> **斷言（assertion）** = 「我預期結果是這樣，不是就報錯」的檢查，例如「狀態碼必須是 200」。

### 為什麼讓 AI 與人協作同一份測試？
同一份契約衍生的 Collection：
- **人**用 GUI（Collection Runner）點按、探索
- **AI / CI / 腳本**用 Newman 在終端機自動跑
- 兩邊**同源、不分岔**

---

## 5. Newman：命令列與 CI 自動化

**Newman** 是 Collection Runner 的**命令列版**（Postman 官方），跑同一份 collection 與 environment，**不必打開 Postman**。

**前提：**
1. 先 `npm start` 把 API 起在 `localhost:3000`
2. 先 `npm run postman:generate` 產生 collection（它是**產物**，由 openapi.json 轉出）

```bash
npx newman run postman/collection.json -e postman/environment.json
```
- `-e` 指定 environment（帳密、baseUrl 從這來）—— 等於把「選對環境」**寫進指令**，不會像 GUI 忘了選
- 建議在 `package.json` 加 `postman:test`（先 `postman:generate` 再 `newman run`）→ **CI 跑同一行，紅燈擋 PR**

### 產生 HTML 報告
```bash
npm i -D newman-reporter-htmlextra
npx newman run postman/collection.json -e postman/environment.json \
  -r htmlextra --reporter-htmlextra-export report.html
```

> 和第三場直播（AI 測試實戰）呼應：openapi.json 是跨專案的最小介面，Postman／Newman 是它衍生的契約測試。

---

## 🎯 新手行動清單

- [ ] 對一個小後端專案說「請協助加入 OpenAPI 文件」，觀察 AI 的計畫（先 Plan Mode）
- [ ] 打開 `/api-docs` 的 Swagger UI 逛逛
- [ ] 把 `openapi.json` 匯入 Postman，試送一個 request
- [ ] 補上「登入後存 token」的 test script
- [ ] 用 Newman 在終端機跑一次，並產出 HTML 報告
- [ ] 記得切換對應的**範例分支**

---

## 📖 名詞小字典

| 名詞 | 白話解釋 |
|---|---|
| **API / 端點（Endpoint）** | 程式溝通的窗口 / 其中一種「點法」（如 `GET /todos`） |
| **OpenAPI（`openapi.json`）** | API 的標準說明書，機器可讀 |
| **Swagger UI** | 把 OpenAPI 變成可瀏覽、可試用的網頁文件 |
| **Schema** | 資料「該長什麼樣子」的規格 |
| **Zod** | 同時做驗證與推導型別的 schema 工具 |
| **Postman** | 用圖形介面測試 API 的軟體 |
| **Collection / Environment** | 請求集合 / 變數組合 |
| **Collection Runner** | Postman 內「一鍵跑完整個集合」的功能 |
| **Newman** | Postman 的命令列版，可自動化與放進 CI |
| **Token / Bearer** | 登入後拿到的通行證 / 把它放在請求裡的標準寫法 |
| **cookie jar** | Postman 自動保存 cookie（登入狀態）的地方 |
| **CI** | 持續整合：自動跑檢查 |
| **localhost** | 你自己的電腦 |
| **Middleware** | 請求處理前的關卡 |
