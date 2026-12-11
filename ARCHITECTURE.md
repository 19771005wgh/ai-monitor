# 系統技術架構文件（ARCHITECTURE）

> 本文件用於記錄系統技術架構、API 串接方式與重要設計決策。完整建置歷程與踩坑紀錄另詳見 `專案架構與建置藍圖.md`。

---

## 1. 系統架構總覽

`all_Monitor` 採用「本機自動化排程 + 靜態公開戰情室」架構，無須額外租用雲端伺服器：

```mermaid
flowchart LR
    Scheduler["Windows 排程\n(run_midnight.bat)"] --> Fetcher["fetch_all.py\n四平台採集與去重"]
    Fetcher --> Data["threads_data.json\n+ report_cache.json"]
    Data --> Gemini["Gemini API\n批次精讀 (含降級備援)"]
    Gemini --> Reports["morning_brief.txt\n+ daily_report.html"]
    Reports --> Gmail["Gmail SMTP (SSL 465)"]
    Reports --> GitPages["Git 白名單推送\nGitHub Pages (index.html)"]
    Slack["Slack #ai-development\n(C0CLDE23606)"] <--> MCP["Slack MCP / Antigravity"]
```

---

## 2. 外部服務與 API 串接方式

| 服務 / 平台 | 串接方式 | 驗證 / 設定位置 | 備註 |
| :--- | :--- | :--- | :--- |
| **Threads** | Playwright + 持久化 Chromium Profile | 本機 `threads_profile/`（不進 Git） | 透過 `--login` 首次登入 |
| **Reddit** | Arctic Shift API（HTTP） | 無須金鑰 | 統一轉 UTC+8 |
| **GitHub** | GitHub Search API（HTTP） | `.env` → `GITHUB_TOKEN`（選填） | 讀取 Top 項目 README |
| **PTT** | `requests` + `BeautifulSoup` | 無須金鑰 | 台灣時間（UTC+8） |
| **Gemini API** | Google AI Studio REST / SDK | `.env` → `GEMINI_API_KEY`, `GEMINI_MODEL` | 搭配 30 天快取與失敗降級 |
| **Gmail** | SMTP over SSL (465) | `.env` → `GMAIL_SENDER`, `GMAIL_APP_PASSWORD`, `GMAIL_RECIPIENT` | 寄送 `daily_report.html` |
| **Slack MCP** | MCP Server (`slack`) | 本機 MCP 設定（Bot Token） | 目標頻道 `C0CLDE23606`；需 `groups:history`（讀）與 `chat:write`（寫） |

---

## 3. 目錄結構與安全邊界

本倉庫的 `.gitignore` 採**嚴格白名單模式（預設忽略 `*`）**：
- **目前放行至公開 GitHub Pages**：`.gitignore`、`.nojekyll`、`index.html`、`threads_data.json`、`morning_brief.txt`、`daily_report.html`。
- **嚴格保持本機私密（絕不推送）**：`.env`、`threads_profile/`、`run_log.txt`、`report_cache.json`、`fetch_all.py`、`run_midnight.bat` 等。
- **跨電腦同步注意事項**：若需透過公開 Git 倉庫同步 `PRD.md`、`ARCHITECTURE.md`、`TASKS.md`、`GEMINI.md`，須經負責人明確確認並加入 `.gitignore` 白名單（且確保檔內不含敏感資訊），或改以私人 Git 倉庫同步。

---

## 4. 重要設計決策紀錄（ADR）

| 編號 | 日期 | 決策主題 | 決策內容與理由 | 狀態 |
| :--- | :--- | :--- | :--- | :---: |
| ADR-001 | 既有 | 白名單 `.gitignore` | 預設忽略所有檔案並僅放行公開靜態頁，防止憑證與登入 Cookie 外洩至公開倉庫 | 採用中 |
| ADR-002 | 既有 | 統一 UTC+8 時區與 30 天 AI 快取 | 解決跨平台時區不一致與重複消耗 Gemini 免費額度的問題 | 採用中 |
| ADR-003 | 2026-12-11 | 導入三檔交接記憶與規則檔 | 以 `PRD.md`、`ARCHITECTURE.md`、`TASKS.md` 及 `GEMINI.md` 固化雙 AI 協作與雙機接軌流程 | 採用中 |
| *(待新增)* | | | | |
