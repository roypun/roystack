<p align="center">
  <img src="assets/social-preview.png" alt="roystack | Roy Pun Notion × AI Public Stack" width="100%">
</p>

# roystack

裝完即可上手的 **Notion × AI 起步包＋日常 AI 實用 Skills**。由香港認證 Notion 顧問 **Roy Pun** 從真實日常工作提煉及去敏，幫你用同一套工具，一邊把 AI 穩陣接進 Notion，一邊令你手上的基礎 AI 工具真正幫到日常寫作、整理與決策。

Download once to get practical skills for starting with Notion and AI, plus everyday skills that make your general AI tools more reliable in real daily work.

> 相關教學文章與系統設計分享：[roypun.com](https://roypun.com/?utm_source=github&utm_medium=roystack) · 追蹤更新：[@notionwithroy](https://www.threads.com/@notionwithroy)

---

## 效果示例：`hk-cantonese-unslop`

<p align="center">
  <img src="assets/hk-cantonese-unslop-demo.png" alt="hk-cantonese-unslop Before and After Demo" width="100%">
</p>

---

## 應該存進 Notion，還是裝在本機？

GitHub 只是公開貨架。按你的日常工具，選一條最適合的路開始：

### 路徑 1（推薦給大多數人）：存進你的 Notion，作為所有 AI 工具的唯一正本

適合使用 Notion AI、同時用多個 AI 訂閱（Claude、ChatGPT、Gemini、Grok），或者不想開 Terminal 的人。

1. 點開想要的 Skill 檔案（例如 [hk-cantonese-unslop/SKILL.md](skills/hk-cantonese-unslop/SKILL.md)），按右上角 **Copy raw file**。
2. 貼進你自己 Notion 的 Skills 資料庫或獨立頁面。若該 Skill 附有 `references/`（例如粵語正字表與 AI 禁用詞表），順手貼成同一頁內的 toggle 或子頁。
3. 以後無論在電腦還是手機，所有連接了 Notion 的 AI 工具都讀取你這一份正本。

> 想先單次試用、暫時不存進 Notion，可以直接把以下一句貼給任何可讀網頁的 AI：
> ```text
> 請先讀取 https://raw.githubusercontent.com/roypun/roystack/main/skills/hk-cantonese-unslop/SKILL.md 的規則，然後按這套標準幫我修改以下草稿：
> ```

### 路徑 2（適合 Claude Code、Codex、Cursor、Antigravity 用家）：本機一行安裝先試玩

適合主要在電腦使用 coding agent、想十秒裝好全套並立即自動觸發的人：

```bash
# 安裝整套 6 個 Skills 到本機
npx skills add roypun/roystack

# 只安裝其中一個（例如香港繁中與廣東話去 AI 味）
npx skills add roypun/roystack --skill hk-cantonese-unslop
```

試用後如果打算跨工具、跨裝置長期共用，建議把整理好的版本移回 Notion 統一維護。

### 單一正本提醒

拿走之後，請選擇 **Notion** 或 **本機** 其中一邊作為你的唯一正本，不要兩邊同時各自修改，免得之後出現兩個版本互相矛盾。

`templates/` 和 `resources/` 內全部都是純 Markdown 檔案。點開檔案，按右上角 **Copy raw file**，直接貼進 Notion 頁面或 Google Sheets 即可使用。

---

## 收錄內容

### 1. Notion × AI 核心 Skills（開始用 AI 幫你整理 Notion）

| 名稱 | 用途 | 裝好後直接點講（觸發示例） | 示範與 Evals |
| :--- | :--- | :--- | :--- |
| [notion-workspace-architect](skills/notion-workspace-architect/SKILL.md) | 用 FLOW 方法設計或審查 Notion 頁面、Database、Linked View 與 Dashboard；先查 schema，預設唯讀。 | 「用 `notion-workspace-architect` 幫我檢視呢個 Notion workspace，先唯讀出建議」 | [審查示範](skills/notion-workspace-architect/examples/sample-review.md) · [Evals](skills/notion-workspace-architect/evals/checks.md) |
| [meeting-review-to-notion](skills/meeting-review-to-notion/SKILL.md) | 整理已完成的 Notion 會議紀錄，修正標題、補齊關聯並抽出已確認行動，不重複寫第二份摘要。 | 「用 `meeting-review-to-notion` 檢視我最近一次會議紀錄，先列提案」 | [提案示範](skills/meeting-review-to-notion/examples/sample-meeting.md) · [Evals](skills/meeting-review-to-notion/evals/checks.md) |
| [evidence-weekly-review](skills/evidence-weekly-review/SKILL.md) | 依據 Notion 真實紀錄與日曆產出每日晨間簡報或每週復盤；嚴格唯讀、分開 Do Date 與 Due Date。 | 「用 `evidence-weekly-review` 幫我做今星期證據式復盤，先唔好改資料」 | [復盤示範](skills/evidence-weekly-review/examples/sample-review.md) · [Evals](skills/evidence-weekly-review/evals/checks.md) |
| [youtube-video-summary](skills/youtube-video-summary/SKILL.md) | 讀取完整 YouTube 逐字稿，檢查有否截斷後，將結構化摘要與行動清單寫回指定 Notion 頁面。 | 「用 `youtube-video-summary` 幫我整理呢頁嘅 YouTube 影片摘要」 | [示範輸出](skills/youtube-video-summary/examples/sample-output.md) · [Evals](skills/youtube-video-summary/evals/checks.md) |

### 2. 日常 AI 實用 Skills（不限 Notion，令你手上的 AI 真正幫到手）

| 名稱 | 用途 | 裝好後直接點講（觸發示例） | 示範與 Evals |
| :--- | :--- | :--- | :--- |
| [hk-cantonese-unslop](skills/hk-cantonese-unslop/SKILL.md) | 針對香港書面繁體中文與廣東話口語去 AI 味、修正常見粵語錯別字與標點，保留原引文與事實。 | 「幫我用 `hk-cantonese-unslop` 執順呢篇廣東話草稿，去 AI 味」 | [前後對照](skills/hk-cantonese-unslop/examples/before-after.md) · [Evals](skills/hk-cantonese-unslop/evals/checks.md) |
| [skill-auditor](skills/skill-auditor/SKILL.md) | 檢視並瘦身 AI Agent Skills，以六個月耐用測試篩選規則，先刪重複內容再補結構檢查。 | 「用 `skill-auditor` 幫我體檢呢份 SKILL.md，邊啲可以刪走？」 | [Evals](skills/skill-auditor/evals/checks.md) |

### 範本（`templates/`）

| 名稱 | 用途 | 建議搭配 |
| :--- | :--- | :--- |
| [ai-evals-no-code-sheet](templates/ai-evals-no-code-sheet.md) | 不寫程式也能建立的 AI Evals 測試表、Pass/Fail 規則寫法與改動前後記錄表。 | [AI Evals 是甚麼？](https://roypun.com/what-are-ai-evals/?utm_source=github&utm_medium=roystack) |
| [personal-voice-profile-starter](templates/personal-voice-profile-starter.md) | 空白個人寫作風格說明書範本（立場、不同平台語域、常用詞與禁用清單）。 | [hk-cantonese-unslop](skills/hk-cantonese-unslop/SKILL.md) |

### 檢查清單與資源（`resources/`）

| 名稱 | 用途 | 對應文章 |
| :--- | :--- | :--- |
| [ai-adoption-triangle-checklist](resources/ai-adoption-triangle-checklist.md) | 導入 AI 前逐層檢查 Data、Workflow 與 AI 的工作表，分清何時只需 template、button 或 automation。 | [AI 導入前先做甚麼？](https://roypun.com/ai-adoption-data-workflow/?utm_source=github&utm_medium=roystack) |
| [ai-collaboration-readiness-checklist](resources/ai-collaboration-readiness-checklist.md) | 給小團隊的 10 條工作空間檢視題，確認資料來源、交接流程、AI 權限與還原安排。 | [AI 協作準備好了嗎？](https://roypun.com/ai-collaboration-readiness-checklist/?utm_source=github&utm_medium=roystack) |
| [notion-workflow-mapping-sheet](resources/notion-workflow-mapping-sheet.md) | 自動化前按最近一次真實執行手寫流程、標明唯一準據與折返點的工作表。 | [Notion 工作流程怎樣畫？](https://roypun.com/notion-workflow-mapping/?utm_source=github&utm_medium=roystack) |
| [notion-structure-decision-tree](resources/notion-structure-decision-tree.md) | 用三個問題決定資料放 Page、Database 還是 Linked View，附分享權限核對清單。 | [Notion Page、Database、Linked View](https://roypun.com/notion-page-database-linked-view/?utm_source=github&utm_medium=roystack) |
| [notion-homepage-audit-checklist](resources/notion-homepage-audit-checklist.md) | 分清官方 Home、Default Page 與自建 Dashboard，5 分鐘清理 Sidebar 與首屏資訊。 | [Notion 自訂首頁是甚麼？](https://roypun.com/notion-customize-home/?utm_source=github&utm_medium=roystack) |
| [multi-agent-notion-context-checklist](resources/multi-agent-notion-context-checklist.md) | 多個 AI 訂閱與工具共用同一份 Notion Context Layer 的設定與安全檢查清單。 | [T3 Code 配 Grok Bot](https://roypun.com/t3-code-grok-bot-setup/?utm_source=github&utm_medium=roystack) |

---

## 相關獨立專案

當一個主題夠完整、適合獨立安裝和持續更新，我會把它拆成獨立公開倉庫：

- [notion-soul-starter](https://github.com/roypun/notion-soul-starter)：放在 Notion 的一頁 AI 工作說明書（Soul）中英範本與檢視 Skill。

---

## 使用邊界與私隱原則

- 本倉庫內所有 Skill 和檢查清單都經過整理與去敏，不含私人資料或真實客戶個案。
- 涉及對外發送訊息、金錢、個人資料或批量修改 Notion 資料庫的步驟，建議保留人手確認。
- 如果你想建立自己的公開工具箱，可以參考我每次發布前核對的 [PUBLISHING_CHECKLIST.md](PUBLISHING_CHECKLIST.md)。

## 授權

[MIT License](LICENSE)。歡迎自由使用、改寫及分享，若註明出處會很感謝。

有使用問題、錯誤回報或新題目建議，歡迎開 Issue 或經 [roypun.com/contact](https://roypun.com/contact?utm_source=github&utm_medium=roystack) 聯絡我。
