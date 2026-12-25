<p align="center">
  <img src="assets/social-preview.png" alt="roy-toolkit | Roy Pun Notion × AI Public Toolkit" width="100%">
</p>

# roy-toolkit

日常工作實測過的 AI Agent Skills、Notion 範本與工作流檢查清單，由香港認證 Notion 顧問 **Roy Pun（潘朗聰）** 整理及公開分享。

Skills, templates, and workflow checklists tested in real Notion and AI work, shared openly for anyone to use and adapt.

> 相關教學文章與系統設計分享：[roypun.com](https://roypun.com/?utm_source=github&utm_medium=roy-toolkit) · 追蹤更新：[@notionwithroy](https://www.threads.com/@notionwithroy)

---

## 30 秒開始使用（不懂寫程式也能上手）

### 使用 AI Agent Skills

如果你使用支援 Agent Skills 的工具（例如 Claude Code、Codex、Cursor 或 Antigravity），可以直接執行：

```bash
npx skills add rp-long/roy-toolkit
```

如果想手動安裝或只取用單一 Skill：

1. 打開 `skills/` 內對應的資料夾（例如 `skills/youtube-video-summary/`）。
2. 把整個資料夾複製到你所用工具的 skills 目錄（例如 Claude Code 的 `~/.claude/skills/<skill-name>/`）。
3. 先讀一次 `SKILL.md`，按你的 Notion 資料庫欄位名稱微調即可開始用。

### 使用範本與檢查清單

`templates/` 和 `resources/` 內全部都是純 Markdown 檔案。點開檔案，按右上角 **Copy raw file**，直接貼進 Notion 頁面或 Google Sheets 即可使用。

---

## 收錄內容

### Skills（`skills/`）

| 名稱 | 用途 | 參考示範 |
| :--- | :--- | :--- |
| [youtube-video-summary](skills/youtube-video-summary/SKILL.md) | 讀取完整 YouTube 逐字稿，檢查有否截斷後，將結構化摘要與行動清單寫回指定 Notion 頁面。 | [示範輸出](skills/youtube-video-summary/examples/sample-output.md) |

### 範本（`templates/`）

| 名稱 | 用途 | 對應文章 |
| :--- | :--- | :--- |
| [ai-evals-no-code-sheet](templates/ai-evals-no-code-sheet.md) | 不寫程式也能建立的 AI Evals 測試表、Pass/Fail 規則寫法與改動前後記錄表。 | [AI Evals 是甚麼？](https://roypun.com/what-are-ai-evals/?utm_source=github&utm_medium=roy-toolkit) |

### 檢查清單與資源（`resources/`）

| 名稱 | 用途 | 對應文章 |
| :--- | :--- | :--- |
| [ai-adoption-triangle-checklist](resources/ai-adoption-triangle-checklist.md) | 導入 AI 前逐層檢查 Data、Workflow 與 AI 的工作表，分清何時只需 template、button 或 automation。 | [AI 導入前先做甚麼？](https://roypun.com/ai-adoption-data-workflow/?utm_source=github&utm_medium=roy-toolkit) |
| [ai-collaboration-readiness-checklist](resources/ai-collaboration-readiness-checklist.md) | 給小團隊的 10 條工作空間檢視題，確認資料來源、交接流程、AI 權限與還原安排。 | [AI 協作準備好了嗎？](https://roypun.com/ai-collaboration-readiness-checklist/?utm_source=github&utm_medium=roy-toolkit) |

---

## 相關獨立專案

當一個主題夠完整、適合獨立安裝和持續更新，我會把它拆成獨立公開倉庫：

- [notion-soul-starter](https://github.com/rp-long/notion-soul-starter)：放在 Notion 的一頁 AI 工作說明書（Soul）中英範本與檢視 Skill。

---

## 使用邊界與私隱原則

- 本倉庫內所有 Skill 和檢查清單都經過整理與去敏，不含私人資料或真實客戶個案。
- 涉及對外發送訊息、金錢、個人資料或批量修改 Notion 資料庫的步驟，建議保留人手確認。
- 如果你想建立自己的公開工具箱，可以參考我每次發布前核對的 [PUBLISHING_CHECKLIST.md](PUBLISHING_CHECKLIST.md)。

## 授權

[MIT License](LICENSE)。歡迎自由使用、改寫及分享，若註明出處會很感謝。

有使用問題、錯誤回報或新題目建議，歡迎開 Issue 或經 [roypun.com/contact](https://roypun.com/contact?utm_source=github&utm_medium=roy-toolkit) 聯絡我。
