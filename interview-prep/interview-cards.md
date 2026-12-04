# 面試速查卡

週五（12/04）17:00 面試前看這份。一個觀念一張卡，每張回答三題：白話、本專案在哪、面試追問。「延伸」是學的時候冒出來的子題，週四再回頭看。

## 速覽：正常情況的兩條流程

同一份 Silver 資料，分兩條路用：**A. BI 分析**（Part A 的 star schema → Power BI）、**B. ML 訓練**（模組 F 的取消預測）。都只寫正常情況。

### A. BI 分析（star schema）

一句話：**Silver 清乾淨 → 先建維度、再建事實（每張單一列、對到下單當時的會員版本）→ gold 放 Warehouse、口徑寫成實體表 → Power BI 只做加總與切片。**

#### A-1　資料準備（每天台北 00:00 的批次）

跟 B 的 Stage 1 前兩步相同：擷取進 Bronze → 檢查表頭、照合約轉型、壞資料進隔離表、去重 → Silver。

#### A-2　建維度（先建，因為 fact 要查它的 key）

| 維度 | 粒度 | 怎麼建 | 重點 |
|---|---|---|---|
| `dim_member` | 一位會員的一個版本（SCD2） | 每天的會員快照和前一份比，等級或城市變了就開新版本；沒變就不開 | `member_level`、`city` 用 Type 2；`member_name`、`birth_date` 用 Type 1。`member_sk = xxhash64(member_id, valid_from)`，重跑算出同一個 key。目前版本 `valid_to＝9999-12-31` |
| `dim_product` | 一個產品一列（Type 1） | 產品清單只有一份，直接覆寫 | 對不到的產品給 -1 |
| `dim_date` | 一天一列 | 範圍由訂單的下單日、出發日算出，不留缺日 | 一張表扮兩個角色：下單日、出發日 |

#### A-3　建事實 `fact_order`

| 步驟 | 做什麼 | 重點 |
|---|---|---|
| 粒度 | 一張訂單一列，存最新狀態（ADR-04） | 先定粒度，才知道金額能不能直接加總 |
| 接 `member_sk` | `member_id` 相同且 `valid_from <= 下單日 < valid_to` | 對到**下單當時**的等級；版本區間不重疊，列數不會膨脹。對不到就整張單進隔離表 |
| 接其他 key | `product_sk`（對不到給 -1）、`order_date_sk`、`departure_date_sk`（沒有出發日就是 NULL） | |
| 金額 | 換算成台幣：`amount_twd`、`net_amount_twd` | |
| 寫入 | 用 `order_id` MERGE，`updated_at` 比較新才覆寫；比對基準是這批開始前的 fact 版本（ADR-05） | 重跑結果相同（冪等） |
| 對帳 | 輸入 = 寫進 fact + 隔離 + 略過，不平就不寫 | 每一列都有去處 |

#### A-4　Gold 與報表（Part C 的 Fabric 設計）

| 步驟 | 做什麼 | 決策 |
|---|---|---|
| gold 放哪 | bronze／silver 在 Lakehouse，gold 放 Warehouse | ADR-06 |
| 指標口徑 | 用哪個金額欄、帶哪些旗標、用哪個日期，寫成實體表 `gold_order_metrics`（每張單一列） | ADR-08：口徑只有一份，Power BI 和問數服務算出的數字一致 |
| semantic model | 量值只做加總與切片，不自己加篩選條件 | Direct Lake 讀實體表，不會退回 DirectQuery |
| 報表 | Power BI 從 semantic model 切：月份 × 會員等級 × 產品 | |

典型查詢（示意）：「每月各會員等級的營收」＝ fact 用 `member_sk` 接 `dim_member`、用 `order_date_sk` 接 `dim_date`，再依月份和 `member_level` 加總 `net_amount_twd`。因為 `member_sk` 對的是下單當時的版本，2 月的單算在 2 月時的等級底下，不會被 3 月升級改寫。

### B. ML 訓練（模組 F）

以模組 F 的訂單取消預測為例。一句話：**資料照 Part A 清乾淨 → 依時間點算特徵、等標籤確定 → 按時間切分訓練與評估 → 驗過再上線、定期重訓。**

#### Stage 1　資料準備（每天台北 00:00 的批次）

目的：把原始資料變成「可信、每天一版」的訓練素材。就是 Part A 那條 pipeline，再多產出標籤表和特徵表。

| 步驟 | 做什麼 | 產出 | Fabric |
|---|---|---|---|
| 1.1 擷取 | 訂單、會員、產品原樣進來 | Bronze | Data Factory 排程 |
| 1.2 清洗 | 檢查表頭、照合約轉型、壞資料進隔離表、依 `order_id` 去重、筆數對帳 | Silver 乾淨訂單 | Notebook（Spark） |
| 1.3 標籤 | 只取**出發日已過**的訂單：出發前取消＝1、沒取消＝0。還沒出發的不給標籤，因為「還沒取消」不等於「不會取消」 | 標籤表 | Notebook |
| 1.4 特徵 | `build_features(orders, as_of＝當天 00:00)`：只用 as_of 以前下單的訂單；取消率只算其中已出發的 | 特徵表，每天一版 | Lakehouse Delta 表 |

1.4 算出的特徵：

- **訂單自己的欄位**：金額、人數、折扣、距出發天數（下單當下就知道，不用處理）。
- **歷史統計**：會員取消率、產品取消率、會員×產品取消率、會員訂單數。
- **平滑**：`(取消筆數 + k × 先驗) / (歷史筆數 + k)`，歷史少就往先驗靠；先驗逐層往粗的找（會員×產品 → 會員×產品類型 → 會員 → 整體）。另附「歷史筆數」，讓模型知道這個值可不可信。

#### Stage 2　組訓練資料

目的：重現「如果在 D 這天上線，手上會有什麼資料」。

| 步驟 | 做什麼 | 為什麼 |
|---|---|---|
| 2.1 選時間窗 | 訓練段 → 空檔 → 部署日 D → 評估段。例：訓練 1 月下的單、空檔到 6/1、評估 6 月下的單 | 空檔 ≥ 最長下單到出發天數，D 那天訓練段的結果才全部揭曉 |
| 2.2 確認整批都有結果 | 訓練段在 D 之前全部出發；評估段也要全部出發才能打分數 | 不用「出發日 < 切點」逐筆篩，否則越靠近切點越只剩短天期訂單 |
| 2.3 對時間點 join | 每筆訂單接上**它下單那天 00:00** 那一版特徵，再接標籤 | 離線拿到的特徵＝上線時這筆會拿到的特徵 |

產出：訓練集 `(X_train, y_train)`、評估集 `(X_test, y_test)`，兩段用同一支特徵函式算出來。

#### Stage 3　訓練與評估

目的：得到「上線後會有的表現」，而不是一個漂亮的離線分數。

| 步驟 | 做什麼 | 重點 |
|---|---|---|
| 3.1 標準化 | scaler 只用訓練集 `fit`，評估集只 `transform` | 評估集的平均、標準差不能漏進訓練 |
| 3.2 訓練 | logistic regression 用訓練集 fit | 模型本身不用特別設計，重點在資料 |
| 3.3 評估 | 評估集算 AUC | 0.5＝亂猜；這個數字代表「在 D 上線的表現」 |
| 3.4 滑動視窗 | D 往後滑（7/1、8/1……），每圈重做 Stage 2～3 | 得到一串 AUC，看穩不穩；也模擬每月重訓 |

產出：每個視窗一個 AUC；穩定的話，用最新一個視窗的模型當上線候選。

#### Stage 4　上線與維運

目的：確認線上跟離線一致，之後持續監控、定期重訓。

| 步驟 | 做什麼 | 重點 |
|---|---|---|
| 4.1 CI 檢查 | 改特徵管線時自動跑**答案打亂測試** | 打亂標籤後 AUC 應接近 0.5；仍偏高＝特徵抄了自己的標籤，不能合併 |
| 4.2 影子測試 | 新模型接真實訂單，只預測、不採用 | 先行指標：線上特徵分布、缺值率跟離線比；結果指標：出發後的線上 AUC 跟離線比 |
| 4.3 正式上線 | 新訂單用**今天 00:00 那版特徵表**查特徵 → 即時預測 | 跟訓練用同一支函式、同一條日界線 |
| 4.4 監控與重訓 | 持續看兩種指標；定期（例如每月）用最新視窗重訓 | 業務若依預測挽留客人，保留不介入的對照組 |

## 目錄
- [0. 儲存與架構](#0-儲存與架構)
  - [0.1 Data lake、warehouse、lakehouse](#01-data-lakewarehouselakehouse)
  - [0.2 DuckDB vs Spark](#02-duckdb-vs-spark)
  - [0.3 Medallion：bronze、silver、gold](#03-medallionbronzesilvergold)
  - [0.4 Microsoft Fabric](#04-microsoft-fabric)
  - [0.5 表格式：Delta、Iceberg](#05-表格式deltaiceberg)
- [1. 資料建模](#1-資料建模)
  - [1.0 星型模型](#10-星型模型)
  - [1.1 SCD](#11-scd)
  - [1.2 事實表粒度與三種型態](#12-事實表粒度與三種型態)
  - [1.3 有時效性的屬性、join 一對多膨脹](#13-有時效性的屬性join-一對多膨脹)
  - [1.4 Ledger 與負數金額](#14-ledger-與負數金額)
- [2. 增量與冪等](#2-增量與冪等)
  - [2.1 MERGE 冪等寫入](#21-merge-冪等寫入)
  - [2.2 取每組最新一筆](#22-取每組最新一筆)
  - [2.3 Time travel 與冪等重跑（ADR-05）](#23-time-travel-與冪等重跑adr-05)
  - [2.4 修正資料：改源頭或規則再重跑](#24-修正資料改源頭或規則再重跑)
  - [2.5 晚到資料、時間欄位和批次日不一致](#25-晚到資料時間欄位和批次日不一致)
- [3. 資料品質](#3-資料品質)
  - [3.1 隔離表與筆數對帳](#31-隔離表與筆數對帳)
  - [3.2 資料剖析（profiling）](#32-資料剖析profiling)
- [4. SQL 與查詢陷阱](#4-sql-與查詢陷阱)
  - [4.1 LEFT JOIN 後用 WHERE 過濾右表](#41-left-join-後用-where-過濾右表)
  - [4.2 數字存成字串、ANSI 模式](#42-數字存成字串ansi-模式)
  - [4.3 NULL 的語意](#43-null-的語意)
- [5. Spark](#5-spark)
  - [5.1 Lazy evaluation、執行計畫、UDF](#51-lazy-evaluation執行計畫udf)
  - [5.2 Shuffle、分區與小檔](#52-shuffle分區與小檔)
  - [5.3 collect 到 driver](#53-collect-到-driver)
- [6. 工程實務](#6-工程實務)
  - [6.1 重跑與失敗處理](#61-重跑與失敗處理)
  - [6.2 uv 與 ruff](#62-uv-與-ruff)
- [7. DE 基礎（T4，依 JD 補強）](#7-de-基礎t4依-jd-補強)
  - [7.1 資料生命週期與上游改欄位](#71-資料生命週期與上游改欄位)
  - [7.2 串流：Event Time、Watermark、Fabric 雙模](#72-串流event-timewatermarkfabric-雙模)
  - [7.3 編排：DAG、邏輯日期、Backfill](#73-編排dag邏輯日期backfill)
  - [7.4 CI/CD、血緣與 Catalog](#74-cicd血緣與-catalog)
- [8. 模組 F：特徵管線除錯](#8-模組-f特徵管線除錯)
  - [8.1 三類洩漏與修正設計](#81-三類洩漏與修正設計)
  - [8.2 存活分析（升級方向）](#82-存活分析升級方向)
  - [8.3 答案打亂測試、空檔的理由](#83-答案打亂測試空檔的理由)
- [9. 陷阱清單](#9-陷阱清單)
  - [9.1 Part A 資料](#91-part-a-資料)
  - [9.2 Part B（buggy_pipeline，11 個問題，結論「不可部署」）](#92-part-bbuggy_pipeline11-個問題結論不可部署)
  - [9.3 Part C](#93-part-c)
  - [9.4 模組 F（7 項，見第 8 類）](#94-模組-f7-項見第-8-類)

---

## 0. 儲存與架構

### 0.1 Data lake、warehouse、lakehouse

**白話**
- **Lake**：原始資料以開放格式的檔案（CSV、Parquet）放在雲端儲存，什麼格式都能先丟進來，任何引擎（Spark、DuckDB）都能來讀。通常放的是**還沒清理的原始資料**。
- **Warehouse**：專門給分析用的資料庫。寫入前要先定好 schema，資料鎖在該產品的專有格式裡，只能用它的引擎查。
- **Lakehouse**：lake 的 Parquet 檔再加一本 transaction log（Delta 的 `_delta_log/`、Iceberg 的 metadata），讓檔案也有資料庫的能力：
  - 可以 `UPDATE`、`MERGE`：每日增量重跑也不會重複（冪等）。
  - ACID 交易：寫到一半失敗不留半成品，修好後重跑就好。
  - time travel：寫錯了可以讀回或 `RESTORE` 到舊版本。VACUUM 會真的刪掉舊檔，預設保留 7 天，過了就救不回來。
- 用詞：講「transaction log」、「ACID 交易」、「time travel」，不要講「版控」，否則對方會聯想到 git 的分支和合併。

**本專案在哪**

lake 和 lakehouse 放在同一個 OneLake（`LAKEHOUSE = "abfss://lakehouse@onelake.dfs.fabric.microsoft.com/dw"`），差別在存成什麼格式：

| 路徑 | 本機替身 | 格式 | 屬於 |
|---|---|---|---|
| `{LAKEHOUSE}/landing/*.csv`（`load_sources()` 讀） | `candidate_package/dataset/*.csv` | 一般 CSV，原始資料 | lake |
| `{LAKEHOUSE}/dim/dim_member`、`{LAKEHOUSE}/fact/fact_order`（`update_dim_member()`、`write_fact()` 寫） | Part A 自己產出的表 | Delta 表 | lakehouse |

- 兩種能力的來源要分清楚：星型模型、去重、清理是 **pipeline 的邏輯**；MERGE、ACID、time travel 是 **Delta 格式**提供的。原始資料也能存成 Delta（例如 bronze 層），所以存成 Delta 不等於已經清理好。
- 一句話版：原始 CSV 落在 OneLake 的 `landing/`，這是 lake 的用法；pipeline 清理建模後寫成 Delta 表放在 `dim/`、`fact/`，這是 lakehouse 的用法，所以每日增量能 MERGE、寫錯能 time travel 退回。
- 和 Part B 的關聯：#9 `write_fact` 用 `mode("append")` 會寫出重複訂單，應該改用 MERGE；#6 覆寫 `dim_member`，要靠 time travel 救回（見 `part_b/prod-recovery.md`）。

**面試追問：warehouse 綁產品，為什麼還有人用？**

綁產品換來的是開箱即用，因為儲存和引擎由同一家公司一起設計、一起調校。

| 好處 | 代價 |
|---|---|
| 少維運：不用管叢集、檔案、VACUUM | 資料困在專有格式，換引擎就讀不到 |
| 幾百人同時查報表一樣快 | 不擅長非結構化資料（log、圖片） |
| 只要會 SQL | 資料量大時，運算費用可能很高 |
| 主鍵、權限、稽核、廠商支援都內建 | |

- 適合資料量中等、以 BI 報表為主、團隊以 SQL 分析師為主、不想養平台工程師的公司。
- 兩邊在靠攏：Snowflake、BigQuery 開始支援 Iceberg；lakehouse 透過 SQL endpoint 提供類似 warehouse 的查詢體驗。

**面試追問：為什麼 bronze／silver 用 Lakehouse、gold 放 Warehouse？（ADR-06）**

- 注意：Fabric 兩種都有，只答「因為平台是 Fabric」太薄，對方會接著問「那 Fabric 也有 Warehouse 啊」。
- 你的初版：「前兩個階段資料變動性還很大，很常需要更動程式；到使用者端的變動較小，才放到 warehouse。」方向可以，但跟 ADR-06 的理由（下游只需要學 SQL）對不上，也沒講代價。
- 〔AI 整理的合成版，面試前用自己的話講順〕
  1. **bronze／silver 放 Lakehouse**：清理邏輯複雜，撞號、狀態機、晚到資料都要逐列判斷，用 Spark 比較好寫、好測；Part A 的 MERGE 和 time travel 重跑也能直接沿用。
  2. **gold 放 Warehouse**：gold 是給下游的穩定成品。營運人員只要會 SQL，就能在 Warehouse 建自己的衍生表；gold 只有 pipeline 能寫，下游唯讀。
  3. **代價**：要維護 Spark 和 T-SQL 兩種工具；`merge_upsert` 要改寫成 T-SQL；Warehouse 鎖整張表，寫同一張表的批次要錯開或重試；time travel 重跑在 Warehouse 上能不能沿用，還沒查證。

**延伸**
- **Delta 和 Iceberg 為什麼有兩種**：兩者解決同一個問題，只是不同公司做的規格。Delta 出自 Databricks，Spark、Databricks、Fabric 用起來最順；Iceberg 出自 Netflix，後來交給 Apache，Snowflake、Trino、Athena、Flink 都能讀寫，另外有隱藏分區。兩者正在靠攏：Databricks 在 2024 年收購了 Tabular，Delta 的 UniForm 可以讓同一張表同時被當成 Iceberg 讀。本專案用 Delta，是因為 Fabric 預設就是 Delta，屬於平台決定，不是比較後選的。詳見今天第 5 題 `table-formats-delta-iceberg.md`。
- **Delta 不是 CLI，也不是產生 Parquet 的工具**：它是一套規格（`PROTOCOL.md`），加上照規格讀寫的函式庫（`delta-spark`），沒有 server。用 Python 類比：JSON 是規格，`json` 模組是照規格讀寫的函式庫。Delta 表就是一般的 Parquet 檔加上 `_delta_log/`。Parquet 管資料長什麼樣，Delta 管哪些檔案算數、怎麼安全地改。
- **引擎做 MERGE 的四步**：(1) 讀 log，知道目前這版有哪些檔；(2) 用 min／max 統計跳過不相關的檔；(3) 把要改的資料寫成新檔，舊檔不動；(4) 寫一筆新的 log 才算 commit。第 4 步沒完成，讀的人看到的還是舊版。兩個程式同時寫入時，沒衝突會自動重試，有衝突就丟出例外。
- **引擎怎麼知道要用 Delta 還是 Iceberg**：不是自己猜的，是你告訴它。有兩種方式：程式裡寫 `format("delta")`，或由 catalog 記錄這張表是什麼格式。兩種格式的資料夾長相也不同：Delta 有 `_delta_log/`，Iceberg 有 `metadata/`。UniForm 的情況是一批 Parquet 檔配兩本 log，資料只存一份。
- **Catalog**：一本「表名對應到路徑、格式、schema」的對照表，所以查詢可以寫表名，不用寫路徑。它也管命名空間和權限。Iceberg 靠 catalog 記住目前是哪一份 metadata。常見的有 Hive Metastore、Unity Catalog、AWS Glue；Fabric lakehouse 內建一個，放在 `Tables/` 下的 Delta 表會自動登記。
- **Landing**：原始檔剛從來源系統送進來時放的區域，原封不動，表寫壞了可以從這裡重跑。在 medallion 架構裡接近 bronze 層。本專案的 landing 是雲端路徑，本機用 `dataset/` 代替。

### 0.2 DuckDB vs Spark

**白話**
- **DuckDB**：單機的分析資料庫，引擎就跑在你的 Python 程式裡，沒有 server，可以想成「SQLite 的分析版」。
- **Spark**：分散式引擎，driver 把工作切小，分給多個 executor 平行做。每次都要先啟動 JVM，資料再小也要付這個成本。
- **怎麼選**：先看資料一台機器吃不吃得下，再看正式平台用什麼。
- 你的初版：「DuckDB 適合在 local 做簡單的驗證，到 prod 則適合 PySpark。」這是常見組合，但要講得出兩者的本質差別（上面兩點）。

**DuckDB 不是不能上 prod**：要看的是資料量、平台和誰要寫入，不是 prod 或 local。
- 適合：資料一台機器處理得完（很多公司只有幾 GB 到幾百 GB）、單一程式寫入。例如每日批次 job、內嵌在應用程式裡的分析、`dbt-duckdb`、MotherDuck。
- 不適合：一台機器吃不下、多個 job 要同時寫同一份資料、平台已經指定 Spark（Fabric、Databricks）。
- **Fabric 上也能用 DuckDB（2026-11-30 查證）**：Fabric 有不開 Spark 的 **Python notebook**，單節點，預設 2 vCores／16 GB，DuckDB、Polars、delta-rs 都已預裝。預設 Lakehouse 掛在 `/lakehouse/default/Files/`、`/lakehouse/default/Tables/`。（[官方](https://learn.microsoft.com/en-us/fabric/data-engineering/using-python-experience-on-notebook)）
  - 官方建議的使用時機：資料壓縮後小於約 1 GB、互動探索、輕量任務。小於約 140 MB 時 DuckDB 比 Spark 快；資料會長大的話直接用 Spark，之後擴充不必改寫程式。（[selection guide](https://learn.microsoft.com/en-us/fabric/data-engineering/fabric-notebook-selection-guide)）
  - 限制：DuckDB 讀 Delta 用 `delta_scan`，寫 Delta 只支援 INSERT（沒有 MERGE、UPDATE，也沒有衝突偵測），MERGE 要交給 delta-rs；Python 引擎寫不了開了 deletion vectors 的表。
  - 和本專案的關係：Part A 需要 MERGE 和冪等重跑，所以 DuckDB 在 Fabric 上也撐不起這條 pipeline，ADR-01 的選擇更站得住。

**本專案在哪**
- ADR-01：Part A 選 PySpark＋Delta。你寫的理由是「正式環境在 Fabric，用 Spark＋Delta 之後不用重寫」。
- 對齊時你的原話：「CSV 是 demo 資料，不能當作 prod 的資料量。」

**面試追問：資料量這麼小，為什麼不用 DuckDB 就好？**
- 你的答案：「因為 prod 在 Fabric，用 Spark 不用重寫。」
- 被追問「但資料真的很小啊」時再補一句：demo CSV 的量不代表正式環境，不拿它當選引擎的理由。

### 0.3 Medallion：bronze、silver、gold

（ETL／ELT 的部分還沒學，之後補進這張卡。筆記在 `learning/0-storage/etl-elt-medallion.md`）

**白話**

同一份資料分成三層，越往下越乾淨：

| 層 | 功用 | 長什麼樣 |
|---|---|---|
| bronze | 原樣保存，留下證據 | 跟來源一樣，欄位多存成字串，加上來源檔名、批次日；只新增 |
| silver | 清理，讓資料可信 | 轉型、統一代碼、去重；不合格的列進隔離表，不直接丟掉；一列一筆明細 |
| gold | 給人用，回答業務問題 | 星型模型、彙總表、業務口徑 |

- **bronze → silver 是資料清理；silver → gold 是建模，再加上業務口徑**（例如營收怎麼算）。
- 一句話版：bronze 原樣保存，silver 清理，gold 建模並定義業務口徑。

**為什麼要分層**
- **規則改了，自己就能重跑**：例如後來才發現 `NTD` 也是台幣。只要改規則，再從 bronze 重跑 silver 和 gold，不用請營運系統重新匯出（上游不一定做得到）。重點不是「不用重跑」，而是「不用靠上游」。
- **查得到來源**：隔離的列記著原值、原因和來源檔。
- **常見的錯**：在 bronze 就轉型或過濾，轉型失敗的列消失或變成 NULL，原值就找不回來了。

**本專案在哪**

| 層 | Part A（本機實作） | Part C（Fabric 設計） |
|---|---|---|
| bronze | 沒做：原始 CSV 就在 `candidate_package/dataset/`，隨時能重讀 | Lakehouse：Data Factory 每日把 MSSQL 訂單變動和整張會員表原樣落地，Kafka 事件也落地一份 |
| silver | `part_a/pipeline/`：`contracts.py` 欄位合約、時間解析、`NTD` 對應 `TWD`、`N/A` 轉 NULL；`quarantine_order` 隔離表；`batch_log` 每批對帳 | Lakehouse：Part A 的 pipeline 搬上來 |
| gold | `fact_order`、`dim_member`、`dim_product`、`dim_date`，用 `merge_upsert` 寫 | Warehouse：fact／dim，加上 `gold_order_metrics`（指標口徑的唯一實體表，ADR-08）；只有 pipeline 能寫 |

**面試追問：Part A 為什麼沒有 bronze？**
本機的原始檔就在 repo 裡，隨時能重讀；正式環境的上游不保證能重給資料，Kafka 也只保留一段時間，所以 Part C 補了 bronze。

**面試追問：其他公司也這樣分嗎？**
很常見，但不是標準。核心都是「原樣 → 清理 → 給人用」，只是名字和層數不同：

| 來源 | 原樣 | 清理 | 給人用 |
|---|---|---|---|
| Databricks、Fabric（medallion） | bronze | silver | gold |
| 傳統 warehouse（Kimball） | staging | （在 staging 或 DW 裡處理） | data warehouse ＋ data mart |
| dbt 專案慣例 | staging | intermediate | marts |
| 其他叫法 | raw、landing | clean、curated | serving、mart |

層數也不固定：有人不做 bronze（像 Part A），有人多加 platinum。medallion 是 Databricks 推廣出來的。

### 0.4 Microsoft Fabric

（筆記在 `learning/0-storage/microsoft-fabric.md`；接自家 MSSQL 的 Copy、Mirroring、CDC 還沒學）

**白話**

Microsoft 把整套資料平台包成一個全託管的 SaaS。儲存、搬資料、運算、報表都在同一個地方，開帳號就能用。

| 元件 | 做什麼 | 對應 Part C |
|---|---|---|
| OneLake | 共用的儲存層，資料存成 Delta | lake 和 lakehouse 的檔案都在這裡 |
| Data Factory | 搬資料、排程 | 每日從 MSSQL 抽到 bronze |
| Lakehouse（Spark） | 用 PySpark 清理、建模 | bronze／silver，Part A 的 pipeline |
| Warehouse（T-SQL） | 用 SQL 寫入、查詢 | gold（ADR-06） |
| Eventhouse（KQL） | 即時資料 | 分鐘級即時儀表板（ADR-07） |
| Power BI | 報表 | 每日報表 |

- **核心賣點**：資料只存一份在 OneLake，不同引擎直接讀同一份 Delta，不用來回複製。
- **跟 Databricks 的差別**：Databricks 以 Spark 為核心；Fabric 是 Microsoft 全家桶，跟 Power BI、Azure、Office 的帳號權限整合得最好。
- 一句話版：Fabric 是 Microsoft 的全託管資料平台。運算有現成的 Spark（還有 T-SQL、KQL），儲存統一在 OneLake，排程、權限、報表都整合在一起。

**我寫的 pipeline 能跑在上面嗎？可以**
- 把 `part_a/pipeline/` 放進 **Notebook** 或 **Spark Job Definition**（上傳 `.py` 執行），主要改的是路徑和表名。
- 執行時 Fabric 臨時分配機器給 Spark，跑完就收回。預設的 starter pool 幾秒就能啟動，要更多機器可以自己設 pool 大小，費用從買的 Fabric capacity 扣。
- Notebook 掛上 Lakehouse 之後，`abfss://...` 的長路徑可以簡寫成 `Files/...`、`Tables/...`，`spark` 也已經建好。

**最簡單的用法**
1. 建 workspace（相當於專案資料夾）。
2. 建一個 Lakehouse，它會自動分成 `Files/`（原始檔，lake）和 `Tables/`（Delta 表，lakehouse）。
3. 把 CSV 拖進 `Files/`。
4. 開 Notebook，掛上這個 Lakehouse，然後執行：

```python
df = spark.read.option("header", True).csv("Files/orders.csv")
clean = df.dropDuplicates(["order_id"])
clean.write.format("delta").mode("overwrite").saveAsTable("silver_orders")
```

5. `silver_orders` 會自動出現在 `Tables/`，可以用 SQL endpoint 查，也可以接 Power BI。

**跟 VM、Web App 的差別**

| | 要自己管什麼 | 適合做什麼 | 比喻 |
|---|---|---|---|
| VM | 全部：作業系統、Java、Spark、排程、儲存、權限 | 什麼都能跑，但都要自己裝 | 租空房子，自己裝潢、買設備 |
| Web App（App Service） | 程式碼 | 一直開著、等 HTTP 請求的網站或 API | 租店面，整天等客人 |
| Fabric | pipeline 程式碼和排程設定 | 批次資料處理、倉儲、報表 | 中央廚房，設備和冷藏都備好，自己帶食譜 |

Web App 不適合跑 pipeline：它設計來快速回應請求，而 pipeline 一跑幾十分鐘、很吃記憶體、跑完就結束。

**排程：Data Factory**
- 在 workspace 新增 **Data pipeline**，拖兩個 activity：「Copy data」把 MSSQL 的資料抽進 bronze，接著「Notebook」跑 pipeline。
- 設定 Schedule，例如每天 02:00，也能設失敗重試和通知。
- 和 Logic Apps 的差別：Logic Apps 是一般的流程自動化，事件觸發、串接各種服務（收信、表單、API），串的是**業務流程**；Data Factory 搬大量資料、依序跑 Spark 或 Notebook、帶批次參數、失敗能重跑，串的是**資料流程**，跑 pipeline 的標準做法是它。

**Catalog：自動登記，不用設定**
- 在 Lakehouse 用 `saveAsTable(...)` 寫出去的表，會自動登記進 catalog。

**SQL endpoint**
- Fabric 為每個 Lakehouse 自動開的**唯讀** T-SQL 入口。Spark 寫好的 Delta 表可以直接用 SQL 查，不用開 Spark。
- 只能 `SELECT`、建 view、管權限，不能 `INSERT`／`UPDATE`，寫入還是要用 Spark。
- SSMS、Power BI 都能連，用起來就像連 SQL Server。
- Spark 寫完後，大約 1 分鐘內才會同步到 SQL endpoint。
- 和 ADR-06 的關係：SQL endpoint 也能讓下游用 SQL 讀，但它是唯讀的，下游不能在裡面建自己的衍生表。所以 gold 放 Warehouse，因為 Warehouse 可以用 T-SQL 寫入。

### 0.5 表格式：Delta、Iceberg

（Delta 和 Iceberg 的來源與差別、MERGE 的四步、catalog，見 0.1 的「延伸」。筆記在 `learning/0-storage/table-formats-delta-iceberg.md`）

**白話**
- **一張 Delta 表＝一個資料夾**，裡面有很多 Parquet 檔，每個檔裝**不同的列**，另外還有 `_delta_log/`。log 記錄每一版由哪幾個檔拼成。
- 改資料時，只重寫被改到的那幾個檔，沒改到的檔繼續沿用；不會每一版都複製整張表。

```text
v0：part-A（O1、O2）＋ part-B（O3、O4）
v1：改 O3 → 重寫 part-B 成 part-C（O3 新狀態、O4）→ v1 ＝ part-A ＋ part-C，part-B 作廢
```

- **Parquet 和 Delta 的分工**：Parquet 有**檔案層級**的 schema（每個檔各記各的型別），但沒有人管新檔和舊檔一不一致，也沒有值的規則。Delta 在 log 裡補上**表層級**的 schema 和約束。Parquet 本身沒有語言、沒有引擎，只是檔案；SQL 是對引擎下指令的語言，兩者之間一定要有一個引擎，例如 DuckDB、Spark、Trino。

**寫入時的兩種檢查**

| | Schema | CHECK 約束 |
|---|---|---|
| 管什麼 | 欄位和型別（形狀） | 值的條件（合不合理） |
| 擋得住 | 把字串寫進 `amount`、多出表裡沒有的欄位 | `amount = -50`、`order_status = 'unknown'` |
| 擋不住 | `-50`（型別是對的） | 多乘 1,000 的金額（仍然大於 0）、`product_id` 不在主檔（跨表）、`NTD` 要對應成 `TWD`（CHECK 只會拒絕，不會修） |

- SQL 資料庫的 `> 0` 也是 CHECK，不是型別。「schema」廣義指整個表的定義，包含約束；Delta 的「schema enforcement」用的是狹義，只指欄位和型別。
- **Delta 和 SQL 資料庫的差別**：Delta 有型別、`NOT NULL`、`CHECK`，**沒有主鍵、唯一鍵、外鍵**。所以重複的 `order_id` 寫得進去（Part B #9 的 append），去重要靠 pipeline：每組取最新一筆，再用 `order_id` MERGE。

**CHECK 怎麼做到的**
- 寫入方的函式庫（例如 `delta-spark`）先讀 log 裡的規則，在寫出 Parquet 前逐列檢查，有一列不符合就丟出例外。這時 log 還沒寫，這次寫入不算數。
- 加約束（`ALTER TABLE ... ADD CONSTRAINT`）時，會先掃描現有的全部資料，有違反就加不上去。之後每次寫入只檢查新寫出的列。
- log 會標明這張表需要支援 CHECK 的寫入者，不支援的引擎依規格必須拒絕寫入。
- 直接把 Parquet 丟進表的資料夾，不會被檢查，但 log 不認得這個檔，所以它也不算數。

**本專案在哪**
- `part_a/pipeline/delta_io.py` 的 `ensure_check_constraints`：只加在關鍵欄位，例如 `amount > 0`、`order_status IN (...)`、`member_sk IS NOT NULL`。約束存在表屬性 `delta.constraints.<名稱>`。
- process-log 2026-10-19「Delta CHECK 約束：只加在關鍵欄位，當最後一道防線」。你當時的理由：「Delta CHECK 是最後一道防線，擋得住繞過管線的寫入。」

**面試追問：Python 已經檢查過了，為什麼還要 CHECK？**
- 你的答案：「不能排除還有其他路徑在更新資料，所以在 pipeline 之外，再加一層表本身的限制。」
- 用詞修正：限制加在 **Delta 表層級**（記在 log 裡），不是 Parquet 底層。寫入的入口有 pipeline、同事的 notebook、手動 SQL、Data Factory；Python 合約只顧得到 pipeline 這一個入口，CHECK 則會擋下所有經過 Delta 寫入的入口。
- 類比：後端驗證加上資料庫約束。

**面試追問：Delta 有主鍵嗎？**
沒有，只支援 `NOT NULL` 和 `CHECK`。重複的 `order_id` 寫得進去，要靠 pipeline 去重加上 MERGE。

---

## 1. 資料建模

### 1.0 星型模型

（筆記在 `learning/1-modeling/star-schema.md`）

**白話**
- **fact**：一列代表一件業務事件（你的答案）。欄位有兩種：**度量**（可以加總的數字，例如 `amount_twd`），以及**指向 dim 的鍵**（例如 `member_sk`）。
- **dim**：描述事件的誰、什麼、何時、哪裡（你的答案：描述 fact 的屬性），報表拿它來篩選和分組。
- 口訣：fact 是要加總的數字，dim 是要怎麼切這些數字。

**本專案在哪**

```text
              dim_date
                 │
dim_member ── fact_order ── dim_product
```

| 表 | 一列代表 | 寫入 |
|---|---|---|
| fact_order | 一張訂單，存最新狀態（ADR-04） | `fact_order.py` 的 `load_order_batch` |
| dim_member | 一位會員的一個版本（SCD2） | `dim_member.py` 的 `write_dim_member` |
| dim_product | 一個產品 | `dims.py` 的 `write_dim_product` |
| dim_date | 一天 | `dims.py` 的 `write_dim_date` |

- dim_date 要單獨一張表，因為日期也有屬性（星期幾、假日、季度），報表可以直接拿來分組。
- **fact_order 是 SCD1 嗎？** 行為很像（只留最新狀態，用 MERGE 覆寫），但 SCD 只用在 dim。fact 這邊要講「**粒度**」：一張訂單一列、存最新狀態（ADR-04 選 A）。你寫的理由：「營收和取消率都以訂單為單位，一張訂單一列就夠。」代價：看不到狀態歷程，要回 bronze 查。

**面試追問：為什麼要拆成 fact 和 dim，不放成一張大表？**
- 你的答案：「每次修改都要找出多列一起更新。」方向對。修正：大表的粒度一樣是一張訂單一列，問題不在粒度，而在**會員資料被重複抄進每一張訂單**。
  - 會員改名：大表要改他所有的訂單列（可能幾百列），dim 只改一列。
  - 重複抄寫容易不一致：改到一半失敗，同一位會員在不同訂單上的名字就不一樣了。
  - 同一張 dim 可以給很多 fact 共用，例如 dim_member 同時給訂單和退款用。
- 反方觀點（被問到再講）：欄式儲存的引擎上，也有人刻意做成一張寬表（OBT，one big table），讓查詢不用 join、速度比較快，代價就是上面那些。常見做法是 gold 層保留星型模型，給特定報表另外產出寬表。

### 1.1 SCD

（筆記在 `learning/1-modeling/scd.md`）

**白話**
- SCD（Slowly Changing Dimension）處理的問題是：**維度的屬性會隨時間改變，舊的值要不要留？**
- 例子：小明 1 月是一般會員，3 月升成 VIP。他 2 月下的訂單，要算在「一般」還是「VIP」底下？

| Type | 做法 | 結果 |
|---|---|---|
| Type 1 | 直接覆寫，只留最新值 | 2 月的訂單也變成算在 VIP，歷史被改寫 |
| Type 2 | 每次改動多開一列新版本，舊版保留，標上有效期間 | 2 月的訂單對到「一般」那一版，歷史正確 |

- 你的答案：「Type 1 直接覆蓋，Type 2 多寫一列代表多一個版本。」正確。修正：差別不在「記錄的細膩度」，而在**要不要保留歷史**。
- 用 Type 1 會出的錯：你答「要用上個月的等級計算時比較難追溯」。要講得更重：**不是難追溯，是追溯不回來，而且錯得很安靜**。
  - 過去的訂單會被算到現在的等級底下，報表照樣算得出數字，沒有任何錯誤訊息。
  - 上個月的報表重跑一次，數字跟當時發出去的不一樣，報表沒辦法重現。

**代理鍵（surrogate key）**
- 倉儲自己產生、沒有業務意義的 key，當作維度表的主鍵。自然鍵（natural key）則是業務本身就有的編號，例如 `member_id`。
- SCD2 一定要用代理鍵：同一個 `member_id` 會有好幾列（好幾個版本），fact 存 `member_sk`，才能對到下單當時的那一版。
- 傳統 warehouse 常用自動遞增（`IDENTITY`）。本專案改用雜湊 `xxhash64(member_id, valid_from)`：
  - 重跑時算出同樣的 key，fact 和 dim 才對得上，這是冪等的一部分；自動遞增重跑會拿到新號碼。
  - Spark 每台機器各算各的，不需要中央計數器。
- Delta 沒有主鍵約束，`member_sk` 不重複是 pipeline 自己保證的（用 `member_sk` MERGE）。

**本專案在哪**

`part_a/pipeline/dim_member.py`（題目 A-1 指定 SCD2）：

| member_sk | member_id | member_level | valid_from | valid_to | is_current |
|---|---|---|---|---|---|
| a1 | M001 | 一般 | 2026-01-01 | 2026-03-01 | false |
| b2 | M001 | VIP | 2026-03-01 | 9999-12-31 | true |

- 欄位分開處理：`member_level`、`city` 用 Type 2；`member_name`、`birth_date` 用 Type 1，因為改名不需要留歷史。
- 目前版本的 `valid_to` 用 `9999-12-31`，不用 NULL，這樣 fact 對版本時可以統一寫成 `valid_from <= d < valid_to`。
- 快照內容跟前一版完全相同時，不開新版本（process-log L11）：SCD2 追蹤的是狀態的變化，不是觀察的次數。
- **Part B #6**：`buggy_pipeline.py` 的 `update_dim_member`，註解寫「以 SCD Type 2 維護」，實際上是覆寫，等於做成 Type 1，歷史消失。

**面試追問：你的 SCD2 怎麼做？**（參考答案，用自己的話講）
- 會員快照每天抽一份，比對前後兩份，等級或城市有變就開新版本。
- `member_level`、`city` 用 Type 2；`member_name`、`birth_date` 用 Type 1。
- 第一版的 `valid_from` 用註冊日，因為訂單可能比第一份快照早；之後各版用發現變動那份快照的日期。`valid_to` 是下一版的 `valid_from`，目前版本填 `9999-12-31` 並設 `is_current`。
- 快照沒變就不開新版本；`member_sk = xxhash64(member_id, valid_from)`，用它 MERGE，所以冪等。
- 題目出處：A-1「dim_member 須以 SCD Type 2 保留歷史」；`members.csv` 同一會員有多筆不同 `extract_date`。Part A 配分寫「SCD2、冪等、粒度」。

**面試追問：會員等級用 Type 1 會怎樣？**
過去的訂單被算到現在的等級，報表照樣出數字、沒有錯誤；上個月的報表重跑，數字跟當時不一樣。

### 1.2 事實表粒度與三種型態

（筆記在 `learning/1-modeling/fact-table-types.md`、`star-schema.md`）

**白話**
- **粒度**：fact 的一列代表什麼。設計 fact 的第一個決定就是它。

| 型態 | 一列代表 | 訂單的例子 | 擅長 |
|---|---|---|---|
| 交易事件 | 發生一件事記一列，只記不改 | 一次狀態變化一列（建立、付款、完成） | 完整歷程 |
| 定期快照 | 固定時間點的狀態 | 每天記一次每張單的狀態 | 某天結束時的存量（庫存、餘額） |
| 累積快照 | 一個流程從頭到尾一列 | 一張單一列，`created_at`、`paid_at`、`completed_at` 走到哪填到哪 | 每一步花多久 |

- 你的答案：交易事件是「狀態機中每個狀態的紀錄」；定期快照是「固定時間記錄訂單狀態」；累積快照是「用一個屬性去記錄資料的改動」。修正累積快照：重點是**一個流程一列，每個里程碑各有一個時間欄位**，流程往前走就把對應的欄位填上。
- **三種可以搭配**：常見做法是以交易事件為底，再從它算出快照。
- **事件裡存「當時的值」**（你提的）：在事件那一列直接存下當時的單價、匯率、會員版本，之後屬性改了也不影響。本專案的 fact 存的是 `member_sk`（下單當時那一版），台幣金額用下單當天的匯率先算好。界線是：只適合不會再修正的值，來源的匯率表如果錯了，就要從 silver 重算。

**本專案在哪：ADR-04 的 fact_order 粒度**

| 選項 | 一列代表 | |
|---|---|---|
| A | 一張訂單，存最新狀態 | ✅ 選這個 |
| B 累積快照 | 一張訂單，加上各步驟時間 | base 沒有歷史狀態時間，欄位大多是空的；還要處理晚到的舊事件（L4 的 25 組） |
| C 交易事件 | 一次狀態變化一列 | 算營收要先取每張單的最新一列，容易重複計算 |

- 你寫的理由：「營收和取消率都以訂單為單位，一張訂單一列就夠。」（參考模組 E 的業務情境）

**面試追問：業務問「平均從下單到付款要幾天」？**
- 你的答案：「gold 是給營收用的，每一列都是最新狀態，沒有每個狀態的更新時間。」說明了為什麼答不出來。
- 還要補上**怎麼辦**：短期回 bronze 或 silver 的原始事件去算；如果這類問題常被問，就加一張累積快照（ADR-04 的選項 B），從事件把 `paid_at` 等欄位算出來。

**Silver 的用處（gold 已經給下游用了，為什麼還要 silver）**
1. gold 要改設計時，從 silver 重做，不用從 bronze 重新清理。
2. 一份清理給很多份 gold 用，清理規則只寫在一個地方。
3. 給需要明細的人用，例如資料科學、臨時分析。
4. 稽核：`quarantine_order`、`batch_log`。
- 口訣：bronze 留證據，silver 是可信的明細，gold 是照業務問題整理好的成品。
- 未查：Part A 的 silver 有沒有保留每一次的狀態變化（週四確認）。

### 1.3 有時效性的屬性、join 一對多膨脹

（筆記在 `learning/1-modeling/time-varying-attributes.md`；join 膨脹沒有獨立筆記）

**白話**
- 會員等級、匯率、價格這類值，只在某段時間有效。要回答「5/15 那時是什麼」，就得把時間一起存起來。
- **兩種時間**：
  - 業務時間：事件真實發生的時間，例如 `updated_at`（你的答案正確）。
  - 系統時間：資料**送到我們手上**的時間，例如放在哪一天的增量檔。你的初版說是「系統跑流程的時間」，要修正。
  - 兩者順序可能不同：5/20 的變更可能比 5/31 的晚到。要判斷「最新」，得先決定照哪種時間排序。本專案 day2 有 6 列 `updated_at` 早於批次日（`notes/dataset/incremental.md`）。

**point-in-time join：對到當時的版本**

```sql
SELECT f.order_id, d.member_level
FROM fact_order f
JOIN dim_member d
  ON f.member_id = d.member_id
 AND d.valid_from <= f.order_date
 AND f.order_date <  d.valid_to      -- 半開區間
```

- 右邊不含：5/31 是舊版的 `valid_to`，也是新版的 `valid_from`。兩邊都含的話，那天的訂單會對到兩版，金額算兩次。
- `valid_to` 用 `9999-12-31`，不用 NULL，因為 `< NULL` 永遠不成立。
- 更簡單的做法：fact 寫入時直接存 `member_sk`，查詢時用等值 join。

**join 一對多膨脹**
- **原因**：join 的 key 在右表不唯一。原始會員快照（一人多份）和 SCD2 dim（一人多版）裡，`member_id` 都不唯一。
- **後果**：1 張訂單變成好幾列，營收重複加總，每列還帶著不同的等級。
- **通則**：join 之前先確認右表的 key 唯一。

**本專案在哪：Part B #7（P0，`build_fact`）**

```python
dim_member = update_dim_member(members)         # 算出了 dim_member
fact = build_fact(converted, members, products)  # 卻傳原始 members
# build_fact 裡：converted.join(members, "member_id", "left")
```

- 兩層問題：(1) 傳錯表，`dim_member` 算出來沒被使用；(2) 就算傳對，SCD2 只用 `member_id` join 一樣會膨脹，要加上時間條件或改用 `member_sk`。
- 你的答案：「會重複算營收，要加時間條件對到當時的版本。」✅
- 面試版：「`main()` 算出 `dim_member` 卻沒傳給 `build_fact`，fact 直接 join 原始會員快照。`member_id` 在快照裡不唯一，訂單被複製，營收膨脹。修法是改用 `dim_member`，加上 point-in-time 條件，對到下單當時的版本。」

**面試追問：訂單怎麼對到下單當時的等級？**（參考答案）
用 point-in-time join，條件是 `valid_from <= order_date < valid_to`。右邊不含，交接那天才不會對到兩版；`valid_to` 用 `9999-12-31`，不用 NULL；fact 存對到的那一版的 `member_sk`，之後等值 join。

**面試追問：Part B 的 SCD2 錯在哪？**（參考答案）
兩個 P0。#6 `update_dim_member` 註解寫 SCD2，實際上覆寫整張表、沒有關閉舊版本、新會員進不來，歷史消失；#7 `build_fact` 沒用算出來的 `dim_member`，直接 join 原始快照，訂單被複製、營收膨脹。修法：#6 用 MERGE 關閉舊版本並新增新版本；#7 改 join `dim_member` 並加上時間條件。

**Part B 的 11 個問題**（週四逐條練習）：#1 CSV 沒 schema（P2）、#2 去重保留任意一筆（P0）、#3 靜默丟 0 元與負數（P1）、#4 匯率 inner join 丟掉全部 TWD（P0）、#5 UDF 慢且 null 當 0（P2）、#6 SCD2 覆寫整張表（P0）、#7 join 原始快照放大（P0）、#8 產品 inner join 丟單（P1）、#9 append 重跑重複（P0）、#10 驗證沒斷言、collect 到 driver（P1）、#11 dim 和 fact 不是原子寫入、批次日有預設值（P1）。

### 1.4 Ledger 與負數金額

（筆記在 `learning/1-modeling/ledger.md`）

**白話**
- **Ledger（帳本）**：只新增，不修改也不刪除。
- **錯了用沖銷**：記錯一筆 1,000 元，不改那一列，而是記一筆 −1,000 元抵銷，再補記正確金額。餘額等於全部加總，每一次變動都留有紀錄，可以稽核。
- 在 ledger 式的系統裡，負數可能是合法的沖銷。但要有證據，例如退款狀態，或能對應到原單。

**本專案在哪：base 的 50 列負數金額**（process-log 2026-10-11「負數？？」、`part_b/evidence.md` E9）
- 查到的事實：狀態多半是已付款或已完成；同一個 `order_id` 沒有對應的正數原單；取絕對值後是正常金額；官方 README 也沒有退款狀態。
- 所以「負數就是退款」沒有依據，比較像正負號錯了，但這也只是推測。

| 選項 | 做法 | |
|---|---|---|
| A 進隔離表 | 不寫進 fact，留下原值和原因 | ✅ 你選的 |
| B 當成退款保留 | 照負數寫進 fact | 證明不了是退款 |
| C 取絕對值 | 改成正數 | 沒有證據就改寫資料 |

- 你寫的理由：「負數在合約層就該擋下。」
- ⚠️ 我曾經記錯成「改成正數」。面試這樣講會被追問「你怎麼知道它原本是正的？」

**兩種處理機制（Part A）**

| 機制 | 用在哪 | 進不進 fact |
|---|---|---|
| 隔離表（`quarantine`，依類別分） | 確定不合格的列，例如負數、合約沒過 | 不進，記下原值和原因 |
| `amount_review` | 疑似有問題但不確定，例如疑似多乘 1,000 | 進，但標上旗標等人確認 |

- 原則：不猜、不丟，留給人判斷。

**面試追問：50 列負數怎麼處理？**
- 你的答案：「負數在 pipeline 會被檢查，之後進入隔離表，整個 pipeline 繼續跑。」✅ 機制正確，還要補上**為什麼**：
  - 不改成正數：沒有證據知道原值，改了等於捏造資料。
  - 不當退款：沒有退款狀態，也沒有對應的原單。
  - 隔離而不是讓整批失敗：一列壞資料不該擋住其他正常的訂單，同時留下紀錄，可以追查。

---

## 2. 增量與冪等

### 2.1 MERGE 冪等寫入

（筆記在 `learning/2-incremental-etl/merge-idempotent-write.md`）

**白話**
- **冪等**：同一批輸入跑一次或跑十次，表最後的狀態都一樣（你的答案：「重複執行還是會得到相同結果」）。
- Python 類比：`d["O1"] = 100` 是冪等的；`lst.append(100)` 不是。
- DE 在意冪等，是因為 pipeline 一定會失敗、被重跑、或收到重送的資料。

**append 的問題取決於粒度（你的觀察），但重跑時一律會重複**

| fact 粒度 | 日常新資料用 append | 重跑同一批用 append |
|---|---|---|
| 一張訂單一列、存最新狀態（`fact_order`） | ❌ 狀態一更新，同一張單就多一列 | ❌ 整批重複 |
| 一次狀態變化一列（交易事件） | ✅ 新事件本來就該新增 | ❌ 同一批事件寫兩次 |

- append 不檢查「這筆是否已經寫過」。交易事件型的 fact 要冪等，可以用事件 ID 做 MERGE，或用 `replaceWhere` 先刪掉這一批再寫。

**MERGE**

```python
(DeltaTable.forPath(spark, "fact/fact_order").alias("t")
    .merge(batch.alias("s"), "t.order_id = s.order_id")   # 用哪個欄位比對，由你指定
    .whenMatchedUpdateAll()
    .whenNotMatchedInsertAll()
    .execute())
```

- 已經存在的就更新，不存在的才新增，重跑結果不變。
- Delta 沒有主鍵，比對的 key 由 `ON` 條件決定。
- ⚠️ **來源本身要先去重**：同一批裡有兩列 O1，MERGE 會報錯（多列來源對到同一列目標）。所以要先取每組最新一筆（見 2.2）。

**本專案在哪**
- **Part B #9（P0，`write_fact`）**：用 `mode("append")`，有兩個問題：day2 送來 day1 訂單的新狀態會多一列；同一天重跑會整批重複。
- Part A：共用函式 `merge_upsert`，`fact_order` 用 `order_id`，`dim_member` 用 `member_sk`。

**面試追問：怎麼讓寫入冪等？**
- 你的答案：「append 不檢查是否寫過，MERGE 用 `order_id` 比對。」✅
- 再補一句：MERGE 之前要先把這一批去重，每張單只留最新一筆。

### 2.2 取每組最新一筆

（筆記在 `learning/2-incremental-etl/latest-row-per-group.md`）

**白話**
- 同一張訂單在一批裡出現多次時，留**業務時間最新**的那一筆（你的答案）。
- 同時間的兩筆要再加一個欄位決定勝出者（例如 `src`），不然每次重跑可能挑到不同的那一筆，就不冪等了。

**寫法：window 函式**

```python
w = Window.partitionBy("order_id").orderBy(F.col("updated_at").desc(), F.col("src").desc())
latest = df.withColumn("rn", F.row_number().over(w)).filter("rn = 1").drop("rn")
```

```sql
SELECT * FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY updated_at DESC, src DESC) AS rn
  FROM orders
) WHERE rn = 1
```

- **`over(w)` 是什麼**：「對每一列，看它所屬那一組的其他列，算出一個值」，而且**不會把列合併**。
  - `partitionBy`：怎麼分組（同一個 `order_id` 一組）。
  - `orderBy`：組內怎麼排序。
  - `row_number()`：在組內排第幾名。
- **和 group by 的差別**：group by 把一組壓成一列，只剩彙總值，拿不回整列；window 每列都留著，只是多一欄算出來的值。
- Python 類比：

```python
for key, rows in groupby(sorted(df, key=k), key=k):     # partitionBy
    for i, r in enumerate(sorted(rows, key=t, reverse=True), 1):  # orderBy desc
        r["rn"] = i                                     # row_number，列都還在
```

**本專案在哪：Part B #2（P0，`clean_orders`）**
- `dropDuplicates(["order_id"])` 遇到同一個 `order_id` 有好幾列時，會**任意留一列**，不保證是最新的。
- 後果：已取消的訂單可能留下「已付款」那一列，營收把取消的單也算進去；而且每次重跑的結果可能不同。
- 你的答案：「`dropDuplicates` 隨機留一列，要用 window 照時間排序，取第一筆。」✅

### 2.3 Time travel 與冪等重跑（ADR-05）

（筆記在 `learning/2-incremental-etl/delta-time-travel.md`；VACUUM 見 0.1）

**背景：狀態機拿新資料和 fact 的現況比對**
- `updated_at` 比 fact 新：正常更新，寫入。
- 不比 fact 新：當成晚到的舊事件，略過並記進隔離表。

**問題：重跑時 fact 已經包含這批的結果**

```text
第一次跑 day2：O1 paid（5/3）比 fact 的 pending（5/1）新 → 寫入
重跑 day2：    O1 paid（5/3）和 fact 的 paid（5/3）一樣新 → 被當成晚到
```

- fact 本身不會壞（MERGE 只在較新時覆寫），但隔離表多出一批「略過」，對帳數字和第一次不同，冪等就不成立。

**解法：比對時用「這批開始寫之前」的 fact**
- `fact_order.py` 的 `_fact_before_batch`：每次都先查目前的版本號，再呼叫 `batch_log.py` 的 `pin_fact_version`。
  - 第一次跑：把目前版本號記進 `batch_start` 表；這時讀到的就是目前的 fact。
  - 重跑：拿當初記下的版本號，用 `versionAsOf` 讀回來。
- 只寫一條路：第一次跑和重跑用同一段程式碼，不需要判斷「是不是重跑」，就不會判斷錯而走錯路。
- 版本號要在開始時記，不能事後從 history 找：這批寫進 fact 0 列時，Delta 不會產生 commit（T6 驗收時發現）。
- 你寫的理由：「為了讓冪等成立，並且可以保證只改動到修改後的資料列。」

**被否決的方案**

| 方案 | 否決理由 |
|---|---|
| 只保證 fact 一致 | 隔離表和對帳每跑一次就不一樣，沒辦法用整表 hash 證明冪等 |
| 重跑前 `RESTORE` | 要好幾張表一起退；如果後面的批次已經寫入，會被一起抹掉 |
| 每批另存快照表 | 每批多存一份接近整張表的資料 |

**限制**：VACUUM 刪掉舊版本的檔案後，time travel 會直接報錯（預設保留 7 天）。README 寫了營運限制：跑 VACUUM 前先確認不需要重跑。Fabric 上未實測。

**面試追問：為什麼重跑要讀這批寫入前的版本？**
你的答案：「重跑時 fact 已經有這批的結果，會被當成晚到；VACUUM 之後就失效。」✅

### 2.4 修正資料：改源頭或規則再重跑

（筆記在 `learning/2-incremental-etl/fix-data-by-rerun.md`）

**為什麼不直接 `UPDATE` 倉儲**
- 會被蓋掉：下次重跑或 MERGE，又用錯的來源算一次，手動改的值被覆寫回去。
- 源頭還是錯的：其他從同一份來源讀資料的報表照樣錯。
- 沒有紀錄：之後沒人知道這個數字為什麼和來源對不上。

**正確修法：先找出錯在哪一層**

| 錯在哪 | 例子 | 怎麼修 |
|---|---|---|
| 來源資料錯 | 營運系統把金額打錯 | 請上游修正後重新送，再重跑 |
| pipeline 規則錯 | `NTD` 沒有對應成 `TWD` | 改規則，從 bronze／silver 重跑 |

- 只重跑、什麼都沒改的話，得到的是一樣錯的結果（你的初版答案只寫了「重跑」）。

**本專案在哪**
- Part A 重跑時有 checksum 檢查，輸入檔變了會擋下來，要用 `--force` 才能強制重跑。
- Part C：gold 對下游唯讀，「資料要修正就回上游，或寫成 pipeline 規則」（例如 `amount_review`）。

**面試追問**
你的答案：「`UPDATE` 會被重跑蓋掉，要先修來源或規則再重跑。」✅

### 2.5 晚到資料、時間欄位和批次日不一致

**白話**
- **晚到資料**：業務時間屬於之前的批次，卻在之後的批次才送到（你的答案：每天送一批，卻在之後幾天才送到）。
- 這是業務時間和系統時間不一致的典型情況（見 1.3）。

**本專案的事實**（`notes/dataset/incremental.md`）
- day2（批次日 07-02）：約 69% 的 `updated_at` **晚於**批次日（最晚到 07-05），原因不明，標為「未證實」。
- 有 6 列的 `updated_at` **早於**批次日，這些是晚到資料。

**Part A 怎麼處理**（ADR-05 背景、process-log L4）

```text
fact：O1 cancelled（5/5）
day2 送來：O1 paid（5/3）← 比較舊
```

1. 不覆寫：MERGE 只在 `updated_at` 比 fact 新時才更新，fact 保持 `cancelled`。
2. 依狀態機分類並記進隔離表：合理的舊事件歸為「略過」；不合理的歸為 `late_event_conflict`，交給人工檢查。資料裡有 25 組。
- 為什麼不能照送到的順序更新：取消的訂單會被改回「已付款」，營收算錯。

**面試追問**
- 你的答案：「舊事件不覆寫，記進隔離表，要看業務時間。」✅ 再補一句「為什麼」：不然取消的單會被改回已付款。
- 被問到 69% 晚於批次日：「這是我發現的異常，可能是批次日的定義不同，或是合成資料隨機產生的，沒辦法證實。所以 pipeline 只用 `updated_at` 判斷新舊，不依賴批次日。」

---

## 3. 資料品質

### 3.1 隔離表與筆數對帳

**隔離表**（詳見 1.4）
- 不合格的列不靜默丟掉，放進隔離表，記下原值、原因和來源。
- Part A 有兩種：`quarantine`（確定不合格，不進 fact）和 `amount_review`（疑似有問題，進 fact 但標旗標）。
- Part B 有三個「靜默丟資料」的 bug：#3 filter 丟掉 0 元與負數、#4 匯率 inner join 丟掉全部 TWD（day1 3,069 / 4,615 筆）、#8 產品 inner join 丟掉對不到的訂單。

**筆數對帳：輸入 = 寫進 fact + 隔離 + 略過**
- 你的答案：「驗證資料量是否正確，同時檢查是否全部資料都有走 pipeline。」✅
- 重點：每一列輸入都要有去處，沒有一列憑空消失。這正好能抓到上面那種「沒報錯、但少了一大批」的 bug。
- Part A：每批寫入前先對帳，不平就報錯、不寫入（E15），結果記在 `batch_log`。

**Part B #10（P1，`write_fact`、`main`）**

```python
all_rows = spark.read.format("delta").load(...).collect()
print(f"✅ 寫入完成，共 {len(all_rows)} 筆")
```

- 你的答案：「只是單純印出資料量，沒有檢查。」✅
- 再補兩點：
  - 不管數字對不對都印「✅」，丟了三分之二的資料也照樣顯示成功。
  - `collect()` 把整張表拉到 driver，表一大就記憶體不足（見第 5 類）；而且數的是整張表的總數，不是這一批的輸入和輸出。

### 3.2 資料剖析（profiling）

**白話**
- profile 的原意是「側寫」。寫 pipeline 之前，先把資料「量一遍」：值域、缺值（包含 `N/A` 這種假缺值）、重複、孤兒 key、格式。
- 你的答案：「先對資料有初步理解，制定對應的清理規則。」修正：規則要根據**實際量到的資料**，不能只靠業務邏輯推測。業務邏輯只會說「金額 > 0」，量過才知道有 50 列負數。
- 是 DE 的通用術語（Great Expectations、ydata-profiling、dbt 測試；Reis & Housley 歸在 data quality 底下）。
- 和 EDA 的差別：方法差不多，目的不同。profiling 問「資料能不能用、哪裡髒」，產出清理規則；EDA 問「資料裡有什麼規律」，產出洞見。profiling 像檢查食材有沒有壞，EDA 像研究這些食材能煮什麼菜。
- 限制：profiling 看得出「哪裡怪」，看不出「為什麼怪」；而且只看得到手上這批。所以流程是：profiling 找出可疑處 → 調查原因 → 決定規則 → 寫成合約（`contracts.py`），每一批都檢查（data validation）。

**本專案的發現**（`notes/dataset/dictionary.md`、ADR-02）

| 發現 | 數量 | 處理 |
|---|---|---|
| 負數金額 | 50 列 | 隔離（1.4） |
| 幣別寫成 `NTD` | 200 列 | 對應成 `TWD` |
| 疑似多乘 1,000 的金額 | 約 40 列 | `amount_review` |
| `product_id` 不在產品主檔 | 120 列 | pipeline 檢查 |
| 下單時間混了三種格式 | — | silver 統一解析 |
| 缺值用字串 `N/A` | — | silver 轉 NULL |
| `order_id` 撞號 | 每天約 600 筆 | ADR-03 |

- 做法：所有欄位先當字串讀進來，再用 `try_cast` 轉型，才看得到哪些值轉不過去。
- 你記得的兩個：「訂單金額有負數，需要確認業務邏輯」、「貨幣單位不統一」✅

**面試講法**：「寫 pipeline 前我先做 data profiling，量每個欄位的值域、缺值、重複和孤兒 key，再把發現寫成資料合約，每一批都檢查。」

---

## 4. SQL 與查詢陷阱

三個陷阱的共通點：都不會報錯，只會讓結果悄悄出錯。

| 陷阱 | 在本專案哪裡碰到 |
|---|---|
| LEFT JOIN 後用 WHERE 過濾右表 | `learning/1-modeling/time-varying-attributes.md` 的 ASOF 空窗實驗 |
| 數字存成字串 | Part B #1（CSV 沒指定 schema）；AI 統計 `amount` 時拿字串比大小（A-3） |
| NULL 的語意 | Part B #6 `eqNullSafe`、#5 `to_twd` 遇到 NULL 回傳 0.0 |

### 4.1 LEFT JOIN 後用 WHERE 過濾右表

**白話**
- LEFT JOIN 的本意是左表一定保留，對不到的右表欄位是 NULL。
- `WHERE` 在 join **之後**才執行。條件寫在右表欄位上時，NULL 跟任何值比較都不成立，對不到的列整列被刪掉，連左表的資料也一起不見，結果等同 INNER JOIN。
- 修法：右表的條件放進 `ON`，或用 `CASE WHEN` 只把值變成 NULL，列保留下來。
- 你的答案：「要看 WHERE 是針對哪裡篩選，如果是對右表的話，會有資料遺失的問題。」✅

**本專案在哪：ASOF 空窗實驗**
- ASOF JOIN：「as of」是「截至某時間點」，每列對到截至那時最新的一筆。DuckDB、ClickHouse 有，Spark SQL 沒有原生語法。只能寫一個不等式，只看 `valid_from`，不看 `valid_to`。
- 情境：銀卡 4/30～5/10、金卡 5/31 起，O1 在 5/15 下單（落在空窗）。

| 寫法 | 結果 | |
|---|---|---|
| 只用 ASOF | `O1, 銀卡` | 對到已經過期的版本 |
| ASOF ＋ `WHERE order_date < valid_to` | `[]` | 訂單消失，LEFT 變 INNER |
| ASOF ＋ `CASE WHEN order_date < valid_to THEN level END` | `O1, NULL` | ✅ 訂單保留 |

### 4.2 數字存成字串、ANSI 模式

**白話**
- 字串逐字元比較（你的答案：看每個字元的編碼順序），所以 `'900' > '1000'` 是 true，跟數字大小相反。排序也一樣：`'1000'` 會排在 `'900'` 前面。
- **ANSI** = American National Standards Institute（SQL 標準的制定者）。ANSI 模式就是照 SQL 標準：
  - 開（Spark 4 預設）：不合法的轉型、溢位、除以 0 直接報錯。
  - 關（Spark 3.x 預設，Fabric 的 3.x runtime 屬於這類）：悄悄回傳 NULL 或截斷的值。

**本專案在哪：Part B #1（P2，`load_sources`）**（`part_b/code-review.md` 4.1）
- CSV 沒有指定 schema，全部讀成字串；`filter(amount > 0)` 靠隱式轉型。

| `amount` | ANSI 關 | ANSI 開 |
|---|---|---|
| `"100"` | 保留 | 保留 |
| `"13100.0"` | 轉成 13100，保留 | 報錯，pipeline 失敗 |
| `"0.5"` | 轉成 0，靜默丟掉 | 報錯 |
| `"1,200"` | 轉成 NULL，靜默丟掉 | 報錯 |

- 影響：ANSI 關時，現在的資料剛好沒事，但上游格式一變就靜默丟單；ANSI 開時，三個增量檔的金額都有小數點，整條 pipeline 失敗。
- 修法：明確定義 `StructType` schema（`amount` 用 `DecimalType(18,2)`）、加上 `FAILFAST`、`enforceSchema=False`（避免上游欄位對調時照位置套錯）。
- AI 統計 `amount` 時也曾拿字串比大小（A-3）。

**面試追問**
- 你的答案：「沒指定 schema 會隱式轉型，要明確定義 schema。」✅
- 再補後果：同一段程式在不同的 Spark 設定下結果不同，可能靜默丟單，也可能整條失敗。

### 4.3 NULL 的語意

**白話**
- SQL 的 NULL 代表「未知」。拿 NULL 做比較或運算，結果還是 NULL（三值邏輯：true、false、unknown）。
- `WHERE` 只留下結果是 true 的列，所以 `WHERE member_level != 'VIP'` **選不到** NULL 的列。
  - ⚠️ 你一開始答「會選到，因為 NULL != VIP 成立」。這是 Python 的直覺：`None != "VIP"` 是 `True`，但 SQL 不是。
- 寫法：`OR member_level IS NULL`，或 null-safe 比較 `IS DISTINCT FROM`（Spark 寫 `NOT (a <=> b)`、`eqNullSafe`）。
- 你的答案：「直接拿 NULL 運算會輸出 NULL；缺值跟 0 是不同的語意，混用會有問題。」✅

**本專案在哪**
- **Part B #6 的變更偵測**：`update_dim_member` 用 `!=` 比對新舊快照。

```text
city 從 NULL 變成 台北，等級沒變：
一般 != 一般 → false；NULL != 台北 → NULL；false OR NULL → NULL → 不留
```

  - 變更沒被偵測到，就不會開新版本，「什麼時候搬到台北」永遠記錄不到，也沒有錯誤訊息。
  - 修法（`code-review.md` #6）：`~F.col("s.city").eqNullSafe(F.col("d.city"))`。
  - 面試版：「SCD2 比對變更要用 null-safe 比較，用 `!=` 的話，NULL 變有值會被漏判，歷史悄悄少一段。」
- **Part B #5 的 `to_twd` 遇到 NULL 回傳 0.0**：
  - 把「不知道」說成「0 元」：營收被低估且看不出來；分不出真的 0 和缺值；也沒辦法隔離。
  - 修法：保留 NULL，讓合約檢查送進隔離表；或改用內建乘法 `F.col("amount") * F.col("rate")`，NULL 會自然得到 NULL。
  - 附註：`part_b/future-improvements.md` 寫了這條在原始程式裡**走不到**（匯率對不到的已經被 #4 丟掉、金額 NULL 的已經被 #3 丟掉），是潛在 bug。

---

## 5. Spark

（ANSI 模式見 4.2。Spark 面試程度：基本是 lazy、transformation／action、UDF、collect；中階是 shuffle、broadcast、skew、分區小檔、`explain()`；進階是 AQE、記憶體調校、Catalyst，題目沒碰到，被問就照實說沒有深入處理過）

### 5.1 Lazy evaluation、執行計畫、UDF

（筆記在 `learning/5-spark/lazy-evaluation-and-query-plan.md`）

**Lazy evaluation**
- 你的答案：「先記計畫，遇到 `count`、`write` 這類 action 才真的開始算。」✅

| 類型 | 例子 | 會不會馬上算 |
|---|---|---|
| transformation | `filter`、`select`、`join`、`withColumn` | 不會，只記進計畫 |
| action | `count()`、`collect()`、`show()`、`write` | 會，整個計畫一起跑 |

- Python 類比：generator，寫完不會算，要 `for` 或 `list()` 才算。
- 好處：Spark 看到完整計畫才能整體優化，例如只讀需要的欄位、讀檔時就先篩選。
- 兩個坑：轉換寫錯，要到 action 才報錯；同一個 df 做兩次 action 會從頭算兩次（可以用 `cache()`；Part A 的 `_fact_before_batch` 用 `localCheckpoint()` 把結果固定下來）。

**`explain()`**：印出 Spark 實際的執行計畫。Part B #1 用它證明 `amount > 0` 被偷偷轉成 `cast(amount as int)`。

**Python UDF 為什麼慢**（Part B #5）
- 你的答案：「要在 Java 物件和 Python 物件之間互換。」✅ 每一列都要從 JVM 送到 Python 程序，算完再送回來。
- 再補一點：優化器看不懂 UDF 的內容（黑盒子），沒辦法優化。
- 一句話：能用內建函式（`F.col("amount") * F.col("rate")`）就不要寫 UDF。

### 5.2 Shuffle、分區與小檔

（筆記在 `learning/5-spark/shuffle-and-partitioning.md`）

**Shuffle**
- 你的答案：「把同一個 key 的資料搬到同一台機器。」✅（一開始答「隨機打亂」是錯的）

```text
原本：機器1 M001 100、M002 50 ｜ 機器2 M001 200、M003 80 ｜ 機器3 M002 30、M001 70
shuffle 後：機器1 M001 ×3 → 370 ｜ 機器2 M002 ×2 → 80 ｜ 機器3 M003 → 80
```

- 會觸發：`groupBy`、一般的 `join`、`distinct`、`orderBy`、`repartition`、window 的 `partitionBy`。
- 為什麼貴：要經過網路搬資料、寫磁碟；資料一多，搬的時間比算的時間還久。
- **broadcast join**：小表複製一份給每台機器，大表就不用搬。例如 `fx_rates`。
- **skew（傾斜）**：某個 key 特別多（大客戶），那台機器做特別久，其他機器都在等。

**分區與小檔：Part B F3（`write_fact` 的 `partitionBy("order_date")`）**
- 你的答案：「每批碰到很多日期，每個日期各寫一個小檔。」✅
- 實測：day1 寫入 62 個分區、62 個檔；day2 MERGE 後新增 63 個檔。每天約 4,600 列，卻多出 63 個小檔。因為增量裡有舊訂單的更新，散在很多天。
- 為什麼慢：每讀一個檔都有固定成本（列檔、開檔、讀 metadata）。搬 1 個大箱子比搬 1,000 個小紙袋快。
- 對策：定期 `OPTIMIZE` 合併小檔；分區粗一點（例如按月）；寫入前 `repartition`；資料量小就不要分區。用 `explain()` 看 `PartitionFilters` 有沒有值，確認查詢有沒有真的用到分區。
- 你當時的判斷：問題成不成立要看 prod 的資料量，demo 資料不足以判斷，所以列在 `part_b/future-improvements.md`「之後改善」。

### 5.3 collect 到 driver

**白話**：driver 是工頭，executor 是工人。

| | 數量 | 做什麼 |
|---|---|---|
| driver | 1 個（跑你 Python 程式的那台） | 規劃、分配工作、收最後的結果 |
| executor | 很多個，分散在不同機器 | 保管資料、做計算 |

- 你的答案：「driver 分配工作，executor 計算；collect 全收到 driver 會爆記憶體。」✅
- 平常資料都留在 executor，只把小結果交給 driver（例如 `count()` 只回一個數字）。
- `collect()` 把所有資料搬到 driver：記憶體不足（OOM）當掉、網路傳輸慢、之後用 Python 迴圈處理也失去平行計算。
- 原則：`collect()` 只用在確定很小的結果上。

**本專案在哪：Part B #10（P1）**

```python
all_rows = spark.read.format("delta").load(...).collect()   # 整張 fact 搬到 driver
for row in all_rows: ...                                     # Python 迴圈數
```

- 應該寫成 `df.groupBy("order_date").count()`，結果只有 62 列。
- #10 的另一個問題是驗證沒有斷言（見 3.1）。

---

## 6. 工程實務

（「明確 schema」見 4.2）

### 6.1 重跑與失敗處理

**本專案在哪：Part B #11（P1，`main`）**

**1. 批次日有預設值**：`def main(batch_date: str = "day1"):`
- 你的答案：「有人忘記帶參數可能導致問題。」✅ 要講清楚是什麼問題：程式不會報錯，而是**每天都重跑 day1**，今天的資料沒有被處理，報表停在舊的數字。
- 修法：批次日設成必填，沒給就直接報錯。

**2. 先寫 dim 再寫 fact，不是原子操作**
- 原子操作：一組動作要嘛全部成功，要嘛全部不算。
- Delta 只保證單一張表的寫入是原子的，跨表不保證（見 0.1）。

```text
寫 dim_member ✅ 前進一版 → 寫 fact_order ❌ 失敗 → dim 是新的、fact 是舊的，兩張表對不上
```

- 你的答案：「破壞原子性；要確保程式碼冪等，讓中斷後重跑可以正常，並記錄批次執行結果。」✅
- Part A 的做法（process-log 定案：「中途停止採冪等步驟＋批次紀錄」）：
  - 每一步都冪等：dim、fact 都用 MERGE（2.1）。
  - `batch_log` 記錄每批狀態；當掉之後整批重跑，結果跟沒當掉時一樣（2.3 的 time travel 也是為了這個）。

### 6.2 uv 與 ruff

**uv 和 `uv.lock`**
- 你的答案：「確保執行環境的套件版本。」✅
- 再補兩點：連間接依賴也一起鎖住，換一台電腦裝出來完全一樣；題目為什麼在意：`candidate_package/README.md` 要求 30 分鐘內能重現。本專案遇過 pandas 3 和 PySpark 不相容，所以鎖了 `pandas<3`。

**ruff（linter）**
- ⚠️ 你一開始說「ruff 是風格檢查」，不完整：它也抓常見的程式錯誤，例如變數沒用到、名稱沒定義。
- Part B 實跑（`part_b/appendix.md`，ruff 0.17.0 預設規則）：抓到 3 個。

| 規則 | 抓到 | 意義 |
|---|---|---|
| UP009 | 多餘的編碼宣告 | 風格 |
| I001 | import 沒排序 | 風格 |
| F841 | `main()` 的 `dim_member` 指派了卻沒用 | 正好是 #7 的症狀 |

- 其他 10 個問題 ruff 和 mypy 都抓不到。
- 你的答案：「ruff 只抓到變數沒用到，業務錯誤要靠測試和對帳。」✅
- 面試版：「素材宣稱『已通過語法檢查』，但 linter 只看語法和常見模式，11 個問題只碰到 #7 的症狀。資料正確性要靠測試和對帳，不能靠 linter。」


## 7. DE 基礎（T4，依 JD 補強）

### 7.1 資料生命週期與上游改欄位

**5 階段**：Generation → Storage → Ingestion → Transformation → Serving。潛流 6 個：Security、Data Management、DataOps、Data Architecture、Orchestration、Software Engineering。
- Fabric 對應：Ingestion＝Data Factory／Eventstream；Storage＝OneLake（Delta）；Transformation＝Notebook；Serving＝Warehouse／Power BI。
- ETL vs ELT：差在轉換在存之前還是之後。Part A 有 Bronze、能改規則重跑，本質是 ELT。

**題目：上游改欄位，Part A 在哪一層、被誰發現？**
- 你的答案（第一次）：「會在 transform 層。」⚠️ 只答一半，沒說機制、漏了 Ingestion 那道。
- 你的答案（重講）：「搬進來前會先檢查整體是否符合結構，過程中再檢查欄位型別；擋不住的是資料數值源頭就計算錯誤。」✅
- 對到程式碼：
  - 欄位改名、增減 → Ingestion，`_check_file` 比對表頭與合約，不符就 `raise SourceFileError`，整批停。
  - 型別改變 → 先全字串讀（`contracts.to_raw_schema`），再 `cast_to_contract` 逐列轉型，壞列帶 `reject_reasons` 進隔離表，筆數對得起來。
  - 擋不住：格式合法但意思錯（源頭算錯、單位從元改成分）。後果是 Serving 層數字錯、沒人報錯。〔AI 補〕補法：分布監控（今天平均值跟過去 N 天差太多就告警）＋ Data Contract 寫明語意。Part A 沒做，面試時直接承認。

### 7.2 串流：Event Time、Watermark、Fabric 雙模

**Event Time vs Processing Time**：事情發生的時間 vs 系統收到的時間。業務指標一律用 Event Time 切 window。
**Watermark**：不是套件，是串流引擎的設定（Spark `withWatermark("event_time", "10 minutes")`、Flink `WatermarkStrategy`）。
- 觸發：watermark＝看過最大的 event_time − 容忍時間，**被新資料推著走，不看時鐘**。越過 window 結尾 → 輸出結果、清 state。
- 比 watermark 早的資料 → 丟掉，沒有錯誤訊息。沒有新資料進來，window 永遠不關。
- 有狀態運算（去重、聚合、join）沒設 watermark → state 只增不減 → 幾天後 OOM。

**題目：每日 window、watermark 10 分鐘，event 12/03 23:58 的訂單**
- (a) 00:03 到 → 你的答案「12/03」✅。理由：watermark ≈ 23:53，12/03 window 還開著。
- (b) 00:20 到 → 你的答案「12/04」❌。window 用 Event Time 切，它只屬於 12/03；此時 12/03 window 已關 → **被丟掉，兩天都沒有這筆**。錯在用了 Processing Time 的思維。
- 怎麼救：你的答案「串流那條會被丟掉，但批次會有紀錄」✅。〔AI 補〕批次隔天用 event_time 重算 12/03、覆寫串流算的數字，才算完整。丟掉的只是計算，原始資料還在。沒有人會重送（送出方已收到確認）；at-least-once 的重送是另一回事，造成的是重複。

**Fabric 雙模**：Eventstream（託管的 broker，App 用 Event Hubs SDK／Kafka client 送過去，也能接 DB 的 CDC）分流 →
- Eventhouse（KQL DB）：快。欄式＋按時間切塊＋每欄索引＋熱快取；**先存再查**，晚到的只要寫進表，下次查詢就會算到。
- Lakehouse ＋ Data Factory 排程 ＋ Notebook 批次：準，財務正本。
- 「快」不準的原因不在引擎：資料還沒到、重複、商業規則（退款、匯率、SCD）。只 append、規則簡單、能接受最近幾分鐘會變 → 只用 Eventhouse 就夠。
- 〔未證實〕Eventstream 本身的視窗聚合有沒有晚到容忍設定，沒查文件，面試不講細節。
- **對到自己的 ADR-07**：選的是 A（Eventstream → Eventhouse → Real-Time Dashboard），**不是 Spark**。Spark Structured Streaming 是被否決的選項 B（要自己顧常駐作業、retry 90 天上限）。「儀表板標初估、以次日日報為準、每天對帳」＝雙模。你的理由：「多學 KQL，換到省心和秒級」。

### 7.3 編排：DAG、邏輯日期、Backfill

**DAG**：步驟畫成只往前的圖；沒依賴的平行，有依賴的等。編排器＝排程＋依賴＋重試＋backfill（cron 只有排程）。
**邏輯日期 ≠ 執行時間**：12/04 02:00 跑的是 12/03 的資料。程式只吃傳進來的日期，不用 `now()`（Part A 的 `batch_date` 必填，見 6.1）。Airflow `{{ ds }}`、Data Factory pipeline 參數。
- 門檻：超過約 5 個有依賴的步驟、或需要 backfill，就不用 cron。Fabric 內建 Data Factory；步驟多、要 code review 才上 Airflow。
- 故障：用 `now()` → backfill 全寫成同一天；重試不冪等的步驟 → 重複。

**題目：day3 起規則錯（NTD），已跑到 day5**
- (a) 你的答案「day3 到 day5」✅。day4、day5 本身沒錯，但拿 day3 的結果當比較基準。
- (b) 你的答案「不能平行，一天一天跑；day4 要比對 day3 修正後的 fact，同時跑會比對到舊的」✅。有狀態依賴 → 循序（Airflow `max_active_runs=1`、`depends_on_past=True`）；每天獨立（整個分區覆寫）才能平行。

**〔AI 讀程式碼發現，未實跑〕Part A 的缺口**：`pin_fact_version` 只要 `batch_start` 裡有這批的紀錄，就回傳當初記下的版本，`--force` 也一樣。所以規則修好後就算循序重跑，day4 比對的仍是**原本 day4 開始前的 fact（含舊的 day3 結果）**，正好是 (b) 說的錯。
- ADR-05 保證的是「同樣輸入、同樣規則」重跑結果相同；「改規則回補」是另一種情境。
- 補法：回補前把 fact（與隔離表、批次紀錄）退回 day3 開始前的版本、清掉 day3～day5 的 `batch_start` 紀錄，再循序重跑。或讓記下的版本跟規則版本綁在一起。
- 面試被問就直接說：設計當時處理的是當掉重跑，改規則回補要另一套程序，會怎麼補。

### 7.4 CI/CD、血緣與 Catalog

**資料版 CI/CD**：多出來的難題是資料不能像程式碼一樣回滾。CI＝lint＋單元測試＋小份假資料跑轉換＋schema 相容檢查；CD＝dev → test → prod，各環境接不同資料來源。
- Fabric：Git integration（workspace ↔ GitHub／Azure DevOps）、Deployment Pipelines（Dev/Test/Prod，deployment rules 換資料來源）、GitHub Actions。常見組合：dev 用 Git＋PR 測試，推 test／prod 用 Deployment Pipelines。
**血緣**：往下游看＝影響分析（改欄位會壞誰）；往上游看＝根因分析。**Catalog**：負責人、說明、敏感等級、認證。Fabric：lineage view、OneLake catalog、Purview；敏感度標籤沿血緣往下游繼承。
- 故障：prod 的 Notebook 還指向 dev Lakehouse；上游改欄位名、沒人知道 CFO 看板在用。

**題目：新增「NTD 當成 TWD」規則，從 PR 到 prod**
- (a) 你的答案「跑 ruff 和單元測試」⚠️ 沒說各自擋什麼。ruff 擋語法與常見錯誤、擋不到業務邏輯；既有測試擋回歸；**漏了新增一條測試**（NTD 假資料進 fact、不進隔離表），修 bug 要附「修前失敗、修後通過」的測試。
- (b) 上線前：你的答案「看 lineage」✅。
- (b) 上線後：你的答案「先重跑過去的批次，再通知受影響的人」✅。〔AI 補〕中間要**驗證差異**（回補前後筆數、營收差多少、隔離表移出幾筆、對帳對得上），通知才有具體數字。部署程式只修之後的批次，歷史要回補；數字無聲地變了，比錯了更傷信任。
- 回補要清 `batch_start`：它像只用 batch_id 當 key 的快取，規則變了 key 沒變 → 週四重跑拿到舊基準（見 7.3）。

## 8. 模組 F：特徵管線除錯

### 8.1 三類洩漏與修正設計

- 一句話：模型考前偷看答案，離線 AUC 0.9+、上線約 0.55。
- 三類：A 特徵含自己的答案（3.1、3.2、3.6）；B 評估方式洩題（3.3 先算特徵後切、3.4 隨機切、3.7 scaler）；C 上線特徵長得不一樣（3.5 `fillna(0)`＝「從不取消」）。
- 核心原則：**時間點正確**，`build_features(orders, as_of)`。as_of＝「假裝現在是這時候」，跟 Delta `versionAsOf`、子主題 3 的「邏輯日期不用 now()」同一個概念。
- 特別設計：標籤等出發日過才確定；as_of＝下單當下最新完成批次的日界線（台北 00:00），因為線上特徵表每天凌晨才更新；訓練、上線同一支函式；**逐層平滑**（會員×產品 → 會員×產品類型 → 會員 → 整體，`(取消+k×先驗)/(筆數+k)`）＋歷史筆數特徵，取代 `fillna(0)` 並保留特徵；未知產品用整體取消率並回報上游。
- 訓練迴圈：每個視窗模擬一次在 D 部署。訓練段（例 1 月）→ 空檔（≥ 最長下單到出發天數）→ D 之後評估段；兩段都要整批出發才用；scaler 只 fit 訓練段；滑動視窗看穩定度。
- 不用「出發日 < 切點」篩：越靠近切點越只剩短天期，`days_to_departure` 分布被扭曲。
- 防再犯：CI 答案打亂測試；影子測試先行指標（分布、缺值率）＋結果指標（出發後 AUC）；保留不介入對照組。

### 8.2 存活分析（升級方向）

- 一張單拆成「每天一列」（粒度改成訂單×天，像 periodic snapshot），每列問「撐到今天的前提下，今天會不會取消」，仍用 logistic regression。
- 還沒出發、沒取消的單＝**右設限**，照樣進訓練 → 空檔可縮短、跟得上最近變化。時間點正確、按時間切仍要做；評估改 time-dependent AUC。
- 需要取消時間欄位，題目資料沒有 → 只列升級方向。
- 你的答案：「只留有結果的會偏向取消，取消率被高估。」✅
- 你的答案：「所以一定要有確定出發後沒有取消的單。」⚠️ 這是**原設計（是非題）**的解法。存活分析的重點是**不用等出發**：還沒取消的單以設限身分進來，就能平衡偏差。

### 8.3 答案打亂測試、空檔的理由

- **空檔**：你的答案「空一段時間是要等訂單有結果」✅。〔AI 補〕部署那天現實中只拿得到已揭曉的結果；用到之後才揭曉的＝偷看評估期間（例：6 月颱風取消潮反映在 5 月訂單的標籤上）。
- **打亂測試**（報告 5.1）：標籤隨機重配給每張單，特徵、切分、訓練、評估**整條重跑**。類比：把標準答案換掉，照抄答案卡的學生還是滿分。
- 抓得到 3.1：你的答案「打亂 label 表現還是很好，代表有標籤洩漏」✅。更精確：特徵是從自己的標籤算的，標籤一換、特徵跟著換，照樣猜中。（第一次答「不知道」，AI 講解後重答）
- 抓不到 3.4：你的答案「別張單的答案被打亂後變亂數，偷看也沒用」✅。→ AUC 掉到 0.5、測試通過、漏抓；所以要防線二（影子測試）。
- 一句話：打亂測試抓「機械性抄自己的標籤」，抓不到「利用真實關聯偷看未來」，因為打亂會破壞真實關聯。

## 9. 陷阱清單

（2026-12-04 由 agent 從繳交物整理，未逐條複查；DQ 報告＝`part_a/data-quality-report.md`。狀態：可能還有，DQ 報告附錄與 process-log 沒逐條讀。）

**題目只明示三處**：「資料中埋有需親自檢視才能發現的問題」、members「同一會員可能有多筆不同 extract_date」、A-2 增量檔含「各種狀況」。其餘是否為刻意埋設，**檔案無法證明，面試別說「出題者故意的」，說「我發現的」**。

### 9.1 Part A 資料

| # | 陷阱 | 怎麼發現 | 處理 | 量級／出處 |
|---|---|---|---|---|
| 1 | **order_id 撞號** | 逐欄比對：會員、金額、下單時間相同的列數是 0 | 判定為 noise，進待查清單、不覆蓋原單 | 每天約 600、三天 1,808；照官方處理取消率 12.73% → 13.31%。ADR-03、DQ §2.2。防守點：排除不了上游允許整張單被改寫 |
| 2 | **晚到的舊狀態** | 同 order_id 跨檔比 updated_at | 舊的不採用，維持已取消 | 25 張、615 萬。DQ §2.5（L4） |
| 3 | **金額多 1,000 倍** | 金額 ÷（定價×人數），正常 0.84～1.28 | 照寫入、列人工確認清單，確認前不計入金額指標（兩次不採用 AI 建議） | 40 張＝0.04% 訂單、28.09% 金額。DQ §2.1 |
| 4 | **負數金額** | AI 當退款，你問「負數？？」，查證無原單、無退款狀態 | 視為合約違反，進隔離表、追上游 | 50 張約 −1,239 萬。DQ §2.4 |
| 5 | **completed 在出發前** | 比出發日與 updated_at，排除時區（差 4～119 天） | 維持「completed＝出團完成」假設，報告註記別誤讀 | 28,578 張。DQ §2.3 |
| 6 | **幣別 NTD** | 值域檢查 | 當 TWD、原值保留；TWD 匯率固定 1 | 200 張、5,456 萬。DQ §3.5 |
| 7 | **下單時間三種格式** | 解析檢查 | 統一換台北時間，無標記當台北 | 6,002 筆，其中 1,003 筆直接讀會差一天。DQ §3.2 |
| 8 | **members 多筆快照（SCD2）** | 題目明示 | 沒變不開版；同日兩筆取較高等級；N/A、1900-01-01 當未知、假值不蓋真值 | 等級變動 434 人、城市 376 人。model.md 第 3 節。防守點：只有 3 次月快照，生效日是近似 |
| 9 | **不在產品清單的 product_id** | join 檢查 | 訂單照計，記為未知產品（-1），保留原 id | 120 張。DQ §3.5 |
| 10 | **重複列** | 逐欄比對 | base 同單差幾秒取最新；同檔兩張不同單同號兩筆都擋 | base 40 組、增量每天 15 組、同號 6 組。**45 組同狀態重送是你自己抓到的**，AI 和三輪驗收都沒抓到 |

只記錄的：折扣 −1 代表未知（300 筆）、6 月訂單 7/2 才到（60 張）、日圓帶小數（80 筆）、未滿 18 歲註冊（398 人）。

### 9.2 Part B（buggy_pipeline，11 個問題，結論「不可部署」）

| 等級 | 問題 |
|---|---|
| **P0** | #2 去重取任意一筆；#4 匯率 inner join 丟掉全部 TWD（day1 66.5%）；#6 `update_dim_member` 實為覆寫；#7 fact join 原始快照而非維度表（一對多放大）；#9 `write_fact` 用 append，重跑重複 |
| **P1** | #3 `amount > 0` 靜默丟 0 元與負數；#8 產品 inner join 丟單；#10 驗證只印筆數＋collect 到 driver；#11 先寫 dim 再寫 fact、`batch_date` 預設 day1 |
| **P2** | #1 CSV 不指定 schema；#5 Python UDF 做乘法、null 當 0 |

- ruff 只抓到 1 個（#7 的 F841），mypy 0 個。
- 你額外做的：實測推翻舊報告兩個說法（`mode("FAILFAST")` 寫法錯；MERGE 來源重複 key 時會靜默插入多列）；prod 復原改成 RESTORE 優先。

### 9.3 Part C

- 沒有新的資料陷阱，承接 Part A：折扣前後、疑似 ×1000、completed vs 已出團、台北日、會員月快照 → 做成語意層黃金問題集的陷阱題；撞號、晚到 → 即時層只取最新狀態、標「初估」。
- 你自己的判斷：不開 CDC，改每日比對會員表。

### 9.4 模組 F（7 項，見第 8 類）

3.1 會員×產品取消率含自己標籤（AUC 0.9999，拿掉降到 0.7275）；3.2 三個特徵用到未來；3.3 先算特徵後切；3.4 隨機切；3.5 補 0；3.6 120 個未知產品；3.7 scaler 切分前 fit、重複列。
- 防守點：合成資料的量級只當佐證，論據用機制。
