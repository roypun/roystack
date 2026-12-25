# Public Release Checklist

每次將日常工作整理出來的 Skill、範本或筆記放上公開倉庫前，逐項核對以下 5 點：

1. **移除真實識別資料**：檢查檔案內沒有真實 Notion page ID、database ID、workspace 名稱、電郵或客戶名字。
2. **移除內部與合作機構內容**：確認沒有包含僱主、合作夥伴、學員或客戶的未公開資料與截圖。
3. **替換本機路徑**：把個人電腦絕對路徑（例如 `/Users/<your-name>/...`）改成通用佔位符或相對路徑。
4. **檢查憑證與密鑰**：確認沒有任何 API key、token、webhook URL 或內部設定檔混入 commit。
5. **寫明前置條件與適用邊界**：在 `SKILL.md` 或 `README.md` 清楚交代所需工具權限、不處理的範圍，以及建議保留人手覆核的步驟。
