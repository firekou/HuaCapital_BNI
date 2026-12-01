# 2026-12-02 例會簡報同步報告

- 同步時間：2026-12-01（例會前一晚）
- 主簡報：[華Capital例會簡報_20261202](https://docs.google.com/presentation/d/19gCpJqTadCAhGcVfNyVe0Z3qoyr1cq4kUx8KHQOS9Jc/edit)（擁有者 ianwu7，11/30 由 20261125 複製；同步期間 Ian 也在同時編輯）
- 比對基準：上次同步時間 2026-11-24 22:54 UTC 之後有修改的會員檔
- 寫入方式：Google Slides 連接器，加 revision 鎖；分組區和備份區兩份會員頁都要改

## 1. 已匯入／已更新的會員（10 位）

| 會員 | 來源檔 | 更新內容 |
|---|---|---|
| 高聿廷 Frank | [Frank 一頁簡報](https://docs.google.com/presentation/d/1jkaIl4qVraF8nOQqvrAICm7fRcqE8X5z00c-whyvb0I/edit)（11/28，比舊檔新） | 三件事改成 AI Token 預算控管／AWS·GCP·Azure／Claude·GPT·Gemini 訂閱採購；我要：AI 課程講師；我有：板橋江子翠事務所、雙連 AI 教育空間 |
| 巫宗俞 | [巫宗俞](https://docs.google.com/presentation/d/13LtBSWwKtiEIV0NY2QIzBgel-hO39x5xoLhseBYrH9w/edit)（11/30） | 我有清單：新增植物生長調節劑、樹脂複合材料（上市）；拿掉半導體、建設公司 |
| 陳品儒 | 陳品儒_(華Capital一頁式簡報範本).pptx（12/01，第 3 頁） | 我有：台灣飲料充填代工廠、人資顧問陪跑 |
| 王嘉禎 | 王嘉禎_(華Capital一頁式簡報範本).pptx（11/30，第 3 頁） | 我要：新增八德大湳 40 坪營運團隊；我有：經理人百大 MVP、12/17 越南辦公室參訪 |
| 邱中裕 | [邱中裕_華Capital一頁式簡報](https://docs.google.com/presentation/d/18GdgVPDjXDFWkK3_mUaR2R5CnvO8ZVys4MUhuvZLAcs/edit)（11/30） | 我要第 1 項：新店兩房到三房新成屋 |
| 周澤鈞 | [周澤鈞 Chris](https://docs.google.com/presentation/d/1hnX22a9UtkGm_V9b_gjF0UFHE2Ze9Tn564D_dc0N_cY/edit)（11/24 深夜） | 我要第 2 項：尋求併購的企業主或出售旅行社公司 |
| 廖閎 Selwyn | [廖閎 Selwyn…的副本](https://docs.google.com/presentation/d/1lIbSVwiu0EO_p3pcelfjORIhJYwj9Tk_kO9xYr4TdcA/edit)（12/01，整頁圖片） | 原本是 OOOO 範本頁，先填入他的文字內容。同一時間有人（應為 Ian）把他的整頁圖片貼到兩份頁面上，現在顯示的是圖片版 |
| 高懷萱 Monica | MANNAN TRADING 圖片頁 | 同上：先填入文字，之後被整頁圖片覆蓋；備份頁圖片比投影片小，已清掉底下會露出來的文字 |
| 葉維中 Rick | 主簡報分組區既有頁 | 用 `duplicateObject` 在主簡報內複製一份到備份區，放在林育寶之後（林育寶頁本來就寫「下一位：葉維中」） |

驗證：回讀後 32/32 個文字框內容正確；高聿廷、廖閎、高懷萱（兩份）都看過縮圖，沒有溢出。

## 2. 用範例頁預留的會員（7 位）
朱鈺萍、郭文、楊必勝、武俊傑、陳宥寧、吳瑋綸、吳健宇：檔案仍是範本，主簡報兩份都保留 OOOO 範本頁（已回讀確認）。

## 3. 有疑問需要確認

| # | 會員 | 疑點 |
|---|---|---|
| 1 | 廖閎 | 主簡報上的圖片寫 **NO.022**，但他的編號是 NO.005（022 是陳品儒）。圖片內容（「美國德州土地開發投資案分享」）也比 Drive 上的檔案新，請他修正圖檔編號 |
| 2 | 高懷萱 | 專業別改成「品牌經營・國際貿易・市場開發」（原本是「食品、保養品貿易」）；圖片上的編號寫 NO.0XX。Power Team 總覽頁要不要跟著改？ |
| 3 | 高聿廷 | 你有兩個檔：「Frank 一頁簡報」（11/28）和「高聿廷_華Capital一頁式簡報」（11/24）。這次採用新的那份，舊的要不要刪或合併？ |
| 4 | 葉維中 | 頁面上仍寫「11/24 Shopline 參訪」，已經過期，請他更新 |
| 5 | 黃昱升 | 仍沒有一頁式，只有 3 分鐘講稿 |
| 6 | 第 3 頁 | 來賓須知範例「011 / 許午威」和楊瀞儀的編號衝突 |

批次檔：`batches/2026-12-02_member_updates.json`

## 4. Frank 確認結果（12/01 晚）

| 項目 | 決定 | 處理 |
|---|---|---|
| 高懷萱 專業別 | 改 | 品牌與國際組分組頁、Power Team 總覽頁都改為「品牌經營・國際貿易・市場開發」（2 處），縮圖確認沒有溢出 |
| 林育寶 專業別（順帶） | 依 11/25 決定 | Power Team 總覽、高資產服務組頁仍寫「家族辦公室－境外投資保單」（全形破折號，上週的替換沒抓到），已改為「遺產規劃與資產國際化」（2 處） |
| 高聿廷 舊檔 | 保留 | 兩份都留著；以後以修改時間較新的那份為準 |
| 葉維中 過期內容 | OK | 不動 |
| 黃昱升、第 3 頁「011 / 許午威」 | OK | 不動 |
| 廖閎 圖片寫 NO.022 | 待確認 | — |
