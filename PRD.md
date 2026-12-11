# 產品需求文件（PRD）

> 本文件用於記錄在 Slack `#ai-development`（Channel ID: `C0CLDE23606`）與 ChatGPT、Gemini 討論定案後的產品需求、功能清單與資料結構。所有正式開發皆以本文件之**已定案規格**為準。

---

## 1. 專案基本資訊

- **專案名稱**：`all_Monitor`（跨平台情報監控 × AI 深度晨報 × 自動寄信與公開網站）
- **協作頻道**：Slack `Big_Hui` / `🔒 #ai-development`（Channel ID: `C0CLDE23606`）
- **協作模式**：Slack 雙 AI 協作（ChatGPT 規劃與審查 × Gemini / Antigravity 實作與修正 × 人工核准）
- **最後更新**：2026-12-11

---

## 2. 產品目標與核心價值

1. **自動化跨平台情報收集**：每日定時採集 Threads、Reddit、GitHub、PTT 之 AI／技術趨勢情報。
2. **AI 深度精讀與晨報輸出**：結合 Gemini API 批次精讀 Top 10 焦點，產出純文字速覽（`morning_brief.txt`）與深度 HTML 報告（`daily_report.html`）。
3. **多管道分發**：自動透過 Gmail 寄送晨報，並同步公開戰情室至 GitHub Pages（`index.html`）。
4. **多機協作接軌**：支援學校桌電與家裡筆電透過 Git 與記憶檔無縫接續開發。

---

## 3. 定案功能清單

| 編號 | 功能名稱 | 需求說明 | 來源（Slack 討論串） | 優先級 | 狀態 |
| :--- | :--- | :--- | :--- | :---: | :---: |
| CORE-01 | 四平台情報採集 | `fetch_all.py` 支援 Threads、Reddit、GitHub、PTT 採集、合併去重與 UTC+8 時區統一 | 既有上線功能 | P0 | 已上線 |
| CORE-02 | AI 批次精讀與快取 | 挑選 Top 10 項目、讀取 README，搭配 30 天快取（`report_cache.json`）由 Gemini API 產出報告 | 既有上線功能 | P0 | 已上線 |
| CORE-03 | 晨報寄信與戰情室同步 | 產出 `daily_report.html` / `morning_brief.txt`、Gmail 自動寄信並推送 GitHub Pages | 既有上線功能 | P0 | 已上線 |
| COLLAB-01 | Slack 雙 AI 協作與雙機接軌 | 串接 Slack MCP（`C0CLDE23606`），建立 `PRD.md` / `ARCHITECTURE.md` / `TASKS.md` 與工作流規則 | 2026-12-11 指令 | P1 | 建置中 |
| *(待新增)* | *(於 Slack 定案後填入)* | | | | |

---

## 4. 資料結構規格

### 4.1 既有核心資料檔

| 檔案名稱 | 格式 | 用途 | 關鍵欄位 / 結構摘要 |
| :--- | :--- | :--- | :--- |
| `threads_data.json` | JSON | 四平台累積貼文與熱度資料庫 | 貼文來源平台、標題／內文、連結、發布時間（UTC+8）、互動熱度指標、`is_today` 標記 |
| `report_cache.json` | JSON | 30 天 AI 精讀快取（僅本機） | 以項目識別鍵對應快取時間與 Gemini 精讀摘要，避免重複消耗額度 |
| `morning_brief.txt` | UTF-8 (BOM) | 純文字晨報速覽 | 每日重點清單，供瀏覽器與記事本直接閱讀 |
| `daily_report.html` | HTML | Top 10 深度精讀報告 | 與 Gmail 寄出內容同版型，並公開於 GitHub Pages |

### 4.2 新增需求資料結構（待定案補充）

- *(後續與 ChatGPT / Gemini 討論定案的新增資料表、欄位或 JSON Schema 請記錄於此)*

---

## 5. 限制與安全原則

- **機密不入版控與 Slack**：禁止將 API Key、密碼、Cookie（`threads_profile/`）、`.env` 或個人敏感資料寫入本文件、Slack 或公開 Git 倉庫。
- **人工核准原則**：AI 提出之架構修改、正式程式碼變更與部署前，皆須經專案負責人確認。
- **既有結構相容性**：擴充新功能時須優先維持既有輸出檔（`index.html`、`threads_data.json`、`daily_report.html`、`morning_brief.txt`）的相容性。

---

## 6. 需求變更紀錄

| 日期 | 版本 | 變更說明 | 決議來源 |
| :--- | :---: | :--- | :--- |
| 2026-12-11 | v0.1 | 初始化 `PRD.md`，納入現有 `all_Monitor` 核心功能與協作結構 | 專案基礎設定 |
