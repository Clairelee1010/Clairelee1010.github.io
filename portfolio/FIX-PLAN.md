# 作品集修復計畫：AI PM／交易所 PMO／FinTech-Web3 PM

**Claire Lee**｜Senior Technical PM（AI / Web3 / FinTech）｜X @ClaireLee_1010
**期限：2026-12-31 跨年前修復完成並發布**（與 Moledao PMO 專案頁同日上線）
依據：portfolio-gap-analysis-2026-12-30.md、dashboard-review-2026-12-30.md
原則：先發布就緒、後深度。一月後續（eval 執行、每日簡報指標、使用者訪談）與跨年前完成項明確切分，不讓未完成項擋住 12/31 發布。

---

## 已完成（Done）

| 項目 | 檔案 | 解鎖角色 |
|---|---|---|
| PMO 案例一頁 | ../moledao-pmo-case-one-pager.md | 交易所 PMO |
| PMO 專案計畫紀錄＋發布頁 | ../pmo-project/PROJECT-PLAN.md、index.html | 交易所 PMO |
| 儀表板審查＋缺口分析 | ../dashboard-review-2026-12-30.md、../portfolio-gap-analysis-2026-12-30.md | 三角色 |
| 本修復套件（本目錄六份） | FIX-PLAN／兩案例／eval 藍圖／修復清單／作品集首頁 | 三角色 |

## 跨年前完成（2026-12-31 前，發布門檻）

| # | 項目 | 負責 | 工時 | 解鎖角色 | 驗收標準 |
|---|---|---|---|---|---|
| 1 | 儀表板數據止血：過時靜態數字更新或加 as-of＋來源、PROTOTYPE 加日期與升級路徑 | Claire（repo）＋Muse（清單） | 半天 | 三角色（可信度） | 見 dashboard-fix-checklist.md A 節逐項打勾；首頁無無日期的靜態數字 |
| 2 | 加 ETF 淨流＋穩定幣淨鑄造兩格（標延遲與來源） | Claire（repo） | 2 小時 | PM／AI PM | 兩格上線或以「資料源待接」佔位＋日期明示，不留空白 Loading |
| 3 | OG 分享卡＋首頁靜態摘要「今日一句話」 | Claire（repo）＋Muse（snippet） | 1 小時 | 三角色（分發） | X 貼連結有圖有結論；無 JS 也看得到摘要 |
| 4 | 案例頁發布：儀表板案例＋大使回饋案例＋PMO 案例 | Muse（已寫）＋Claire（確認數字） | 1 小時 | 三角色 | 三案例可由作品集首頁點入；待填欄位已填或明示 |
| 5 | 作品集首頁上線（portfolio-index.html） | Claire（push） | 30 分 | 三角色 | clairelee1010.github.io 下可開；三種角色閱讀路徑可點 |
| 6 | PMO 專案頁發布（/moledao-pmo/） | Claire（push） | 30 分 | PMO | 12/31 上線，與 Job Clinic 直播同日 |
| 7 | Eval 藍圖公開（設計文件，非結果） | Muse（已寫） | — | AI PM | eval-suite-v1.md 連結進作品集，標示「執行中、結果一月公布」 |
| 8 | 方法與資料來源一頁（歸因概念、更新頻率、限制、標籤定義） | Claire＋Muse | 半天 | AI PM／PM | 儀表板有 /method 或等價頁面連結 |

跨年前不做：eval 實際跑分、每日簡報排程、訪談、demo 影片、合規 teardown。這些進一月清單，不擋發布。

## 一月後續（2027-01，補硬證據）

| # | 項目 | 負責 | 工時 | 解鎖角色 | 驗收標準 |
|---|---|---|---|---|---|
| 9 | Eval 執行：50 題 golden set 標註完成、跑 2 個模型、2 頁報告（通過率、失敗模式、成本/延遲） | Claire＋Muse | 3–5 天 | AI PM（決勝件） | 報告公開；通過門檻與上線門寫明 |
| 10 | 每日簡報上線：繁中 5 點簡報排程＋X 草稿＋訂閱/回訪埋點 | Claire＋Muse | 2 天＋累積 2–4 週 | PM／AI PM | 真實數字進案例頁 impact 欄（哪怕小） |
| 11 | 使用者證據：5 場輕量訪談（Moledao 社群／Job Clinic 求職者） | Claire | 2 天 | PM | 一頁洞察＋因此改的 2 個決策 |
| 12 | 2 分鐘 demo 影片（直式＋橫式） | Muse | 半天 | 三角色 | 結尾導向案例頁；靜音可懂 |
| 13 | README 升級：架構圖、資料來源表、限制、roadmap | Claire＋Muse | 半天 | AI PM／PM | repo 首頁可讀 |
| 14 | 交易所領域補強件（二選一做深）：KYC/AML 合規 teardown 或資金費率/清算 teardown | Claire＋Muse | 2–3 天 | PMO／交易所 PM | 一份含轉換-風險-成本量化的 PRD 練習 |
| 15 | AMA／Job Clinic 活動回顧（時程、風險登記、go/no-go、事後檢討） | Claire＋Muse | 半天 | PMO | 回顧頁連結進 PMO 案例 |
| 16 | Robi 邊界明示或接真 RAG＋逐句引用 | Claire | 視路線 | AI PM | 頁面明示腳本/模型邊界，不留落差 |

## 風險與誠實邊界

- 數字只用已知事實（421 分、建議 32/164、反饋 22/111、內容 14/30、官方 13+14）；使用數據、流量、Robi 是否接模型未驗證，案例中標「待填」不編造。
- 大使案例身分：參與者 delivery lead，非計畫設計者；不等於受監管交付。
- 12/31 發布的是「修復後的第一版作品集」，eval 結果與 impact 數字一月補上後更新版本號，不假裝完成。
