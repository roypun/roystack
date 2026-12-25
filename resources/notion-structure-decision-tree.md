# Notion Page、Database、Linked View 決策速查表

這份速查表配合文章 [Notion Page、Database、Linked View：三個問題，揀啱資料放法](https://roypun.com/notion-page-database-linked-view/?utm_source=github&utm_medium=roystack) 使用。

先記住基本分工：Page 承載內容，Database 管理一組同類記錄，Linked View 把已有資料帶到另一個使用位置，每次打開仍然是同一頁。

---

## 第一步：三個問題判斷是否需要 Database

只要對以下任何一題答「是」，就值得考慮放進 Database：

| 問題 | 是 -> 傾向 Database | 否 -> 普通 Page 已足夠 |
| :--- | :--- | :--- |
| 1. 會持續新增同類記錄嗎？ | 每週會議、學習筆記、客戶個案會不斷累積。 | 單一說明頁、固定指南，更新時直接改原頁。 |
| 2. 需要按共同欄位找回和處理嗎？ | 會按日期、主題、狀態或負責人篩選及回顧。 | 只需閱讀全文，毋須篩選或排序。 |
| 3. 需要連到另一組有自己內容的記錄嗎？ | 會議紀錄要連去 Project，任務要連去客戶記錄。 | 簡單標籤已經夠用，毋須跨表關聯。 |

---

## 第二步：共用舊 Database 還是開新一個？

- **先共用原有 Database**：來源不同（例如影片、文章、課堂筆記），但用途、管理欄位和分享對象相近時，共用一個資料庫加分類欄位，日後更容易一起回顧。
- **改開新 Database**：兩組資料的欄位需求截然不同（例如任務 vs 日記），或者分享對象和權限邊界不同（例如私人筆記 vs 交給客戶看的資料）。

---

## 第三步：新增 Linked View 前的 4 項核對

- [ ] **最少欄位原則**：先保留真正用來篩選、排序與查找的欄位（例如名稱、日期、主題），其餘有需要再加。
- [ ] **驗證單一來源**：建一篇測試記錄，檢查兩個入口同時看到它，改標題兩邊同步更新；移除標籤後，它只離開有設 filter 的窗口，仍留在無 filter 窗口。
- [ ] **刪除前看清對象**：刪除 View 只移除查看方式；移除 Linked Data Source 只解除連結；刪除 View 內的記錄會把原本的 Page 移進 Trash，影響所有窗口。
- [ ] **分享前檢查來源權限**：View 的 filter 只控制畫面顯示，不代表存取安全。把含 Linked View 的頁面分享出去前，務必同時核對來源資料庫權限。

---

## 三句小練習（套用到你手上的一份資料）

1. 它會跟 `＿＿＿＿＿＿` 這類記錄一起管理，所以我先用 `Page / 現有 Database / 新 Database` 保存。
2. 我會按 `＿＿＿＿＿＿` 找回它，所以目前只需要 `＿＿＿＿＿＿` 這個欄位。
3. 當我打開 `＿＿＿＿＿＿` 頁面時需要看到它，所以會在這裏放一個按 `＿＿＿＿＿＿` 篩選的 Linked View。

---

> 原文與設定示範：[roypun.com/notion-page-database-linked-view](https://roypun.com/notion-page-database-linked-view/?utm_source=github&utm_medium=roystack)
