# 多 AI 工具共用 Notion Context Layer 設定清單

這份清單配合文章 [T3 Code 配 Grok Bot：我現在怎樣分工四個 AI 訂閱，Notion 又放在哪一層](https://roypun.com/t3-code-grok-bot-setup/?utm_source=github&utm_medium=roystack) 使用。

AI 工具和訂閱會不斷更替，如果工作規則與進度散在各自的聊天視窗，每次換工具都要重頭交代。把 Notion 放在底層作為共用的 Context Layer，換哪個 AI 接手都讀同一份背景。

---

## 一、三層分工規劃

| 層級 | 負責甚麼 | 你目前選用的工具 |
| :--- | :--- | :--- |
| **人（最上層）** | 定方向、設定界線、確認關鍵決定、覆核成果。 | 你自己 |
| **AI 執行與派工層（中間）** | 固定規則與重複任務交給 orchestrator 或自動化；方向未定、需要逐步判斷的工作自己開 session 處理。 | `＿＿＿＿＿＿＿＿＿＿`（例：Claude Code / Codex / Gemini / T3 Code / Grok Bot） |
| **Notion Context Layer（底層）** | 保存共同規則、專案背景、任務狀態與審核交接，讓人和每個 AI 讀同一份資料並寫回結果。 | Notion（經官方或授權 MCP 連接） |

---

## 二、開始前的 5 項基礎檢查

- [ ] **準備一頁共用規則（Soul）**：把你的身份、唯讀範圍、確認界線與語言偏好集中寫在一頁 Notion，可參考 [notion-soul-starter](https://github.com/roypun/notion-soul-starter)。
- [ ] **準備一個集中任務與交接位置（Tasks DB）**：所有交給 AI 的工作都集中記錄，換工具接手時看同一頁即可。
- [ ] **固定每件交接任務必寫的三行**：在 Task 頁面固定留低「現在狀態」、「成果連結」與「需要我決定的事」。
- [ ] **確認執行主機與權限**：若使用手機遠端向家中電腦派工（例如 T3 Code），先確認電腦保持開機與連線，並檢查每個 AI 工具的讀寫範圍。
- [ ] **保護遠端 MCP 連結與憑證**：任何可操作本機電腦或工作區的 MCP 連結都等同鎖匙，只放入自己的受信任帳戶，絕不貼進公開筆記、截圖或群組。

---

## 三、每件新工作的入口選擇

選一件今星期會出現的工作，回答兩條問題：

1. **這件事有固定規則和明確驗收標準嗎？**
   - 有 -> 把規則寫進 Notion 指引或 Skill，交給自動化或 orchestrator 試跑，結果寫回 Task 頁待你審核。
   - 沒有（方向未定、需要邊看邊判斷）-> 自己開一個專注的 AI session 逐步討論，定案後再把結論寫回 Notion。
2. **如果今天主力 AI 達到用量上限，下一個 AI 需要重問我背景嗎？**
   - 若需要重問，代表該專案的決定或最新狀態還停留在對話框內，補寫進 Notion 專案頁或 Task 頁即可打通交接。

---

> 原文與實際分工示範：[roypun.com/t3-code-grok-bot-setup](https://roypun.com/t3-code-grok-bot-setup/?utm_source=github&utm_medium=roystack)
