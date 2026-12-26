# Operating Principles Behind roystack

這頁整理這套 8 個 Notion × AI Skills 背後真正守緊的工作原則。這裏只寫我日常工作確實執行緊的習慣，不包含未經實踐的口號。

---

## 一、我在日常 Notion × AI 工作總結的 4 條原則

1. **先理順 Data 同 Workflow，最後先談 AI**
   AI 會放大你原本的系統。資料來源未統一、負責人未寫清楚之前，先不要急住比較工具；能用 Notion template、button 或簡單 automation 處理的步驟，就不用硬上 AI。
2. **高影響動作必先問人確認**
   單頁、可還原的整理可以直接執行；但刪除、封存、批量修改、跨多個 database 寫入、對外發送訊息或擴大分享權限，AI 必須停下來等人確認。
3. **線索不等於完成證據**
   日曆邀請不代表出席，頁面最後修改時間不代表任務完成，草稿狀態不代表已發布。每次匯報或復盤前，必須核對實際結果，並坦白交代未驗證或缺少資料的部分。
4. **每類資訊只保留一個正本，日期與狀態各司其職**
   規則放在一頁 Notion Soul，任務把 `Do Date`（計劃動手日）同 `Due Date`（真正截止日）分開，跨頁查看用 Linked View 而非複製多份檔案。

---

## 二、我從 `pstack` 吸收並融入日常 Soul 的 5 條原則

以下五條原則改編自 Lauren Tan 開源的 [pstack（cursor/plugins）](https://github.com/cursor/plugins)，我在真實重整 Notion 系統與網站的過程中測試過非常有效，因此濃縮成一句一條寫進自己的 Notion Soul，讓每個 AI 工具都會跟從（詳見 [pstack 教學文章](https://roypun.com/pstack-notion-soul/?utm_source=github&utm_medium=roystack)）：

1. **給出真實判斷，不預設同意**：當新增範圍或做法不值得做，直接提出反對理由。
2. **先刪減，再新增（Subtract before you add）**：增加新欄位、新規則或新頁面之前，先刪走重複、無用與過期的結構。
3. **把重複教訓寫進結構（Encode lessons in structure）**：同一個錯重複出現時，改進 template、欄位規則、腳本或 Pass/Fail eval，不再只加文字提醒。
4. **兩次修正失敗就測試前提（Attack the premise）**：基於同一個假設改了兩次仍不行，先停下來寫出那個假設並直接驗證。
5. **保護對話工作記憶（Guard the context window）**：大量原始資料不要硬塞進主對話，先拆出來處理並只保留精簡摘要。

> 如果你需要完整的軟件工程 playbook，建議直接參考原作者的 [cursor/plugins (pstack)](https://github.com/cursor/plugins)；`roystack` 只收錄我在真實 Notion 與日常知識工作實際在用的 Skills 與檢查表。
