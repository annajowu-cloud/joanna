# 星盤大師｜單一管理者／多個案資料架構

## 已確認的產品權限決策
- 僅 JT 一位系統登入者。
- 不開放訪客、客戶註冊或第二位登入者。
- JT 可建立與管理任意數量的個案。
- 個案是資料夾／檔案管理單位，不是登入帳號。
- 每個個案可有多個出生資料版本、排盤版本、解盤版本與推運快照。
- 不提供個案本人登入或自行查看的功能。

## 權限模型
採單一 owner 身分：
1. Supabase Auth 只建立 JT 一個帳號，關閉 public sign-up。
2. owner_profiles 只允許管理者在 Supabase SQL Editor 手動建立唯一 owner 記錄；瀏覽器端不可新增、修改或刪除角色。
3. 所有個案及子資料表均有 owner_user_id。
4. PostgreSQL Row Level Security (RLS) 每次讀寫都要求 owner_user_id = auth.uid() 且 is_astro_master_owner() = true。
5. 不建立 public／anon 資料存取政策；service_role key 僅限伺服器環境，絕不放前端。
6. 此架構支援一個 owner 管理多個 case，不代表每個 case 都是不同帳號。

## 個案資料層級
- cases：個案名稱、備註、標籤、封存狀態。
- birth_inputs：出生年月日時分、原始地點文字、解析後座標、IANA timezone、UTC offset 與來源；每次修改出生資料建立新版本。
- chart_calculations：Placidus 設定、黃道／交點設定、星曆與計算引擎版本、完整 chart JSON、驗證狀態；每次重算建立新版本，不覆蓋舊結果。
- interpretations：綁定 chart_calculation_id，保存完整報告、prompt 版本與模型識別。
- transit_calculations：綁定出生資料快照，保存推運方法、目標期間、設定及結果快照。
- audit_logs：記錄建立、修改、刪除及匯出等管理操作。

## 不可變更的資料規則
- 改名、備註、標籤不更動命盤。
- 修正出生日期／時間／地點時建立新的 birth_inputs 版本。
- 重新排盤建立新的 chart_calculations 版本；舊盤保留。
- 解盤報告綁定特定 chart_calculations 版本，不隨新排盤改寫。
- 開啟歷史個案只讀取已保存結果，不自動重算。
- 刪除個案前需二次確認；刪除個案時其相關資料依 FK 規則一併刪除。正式版可先封存取代立即刪除。

## 隱私與安全
- 所有資料只供 owner 登入後讀取。
- 出生日期、時間、地點與命盤報告均按個人資料保護。
- 不在公開 Repository 放真實個案資料、出生資料、API keys、service_role keys 或資料庫連線密碼。
- 目前 GitHub repository 的可見性尚未變更；此架構文件與 SQL 僅是程式規格，不代表資料庫已建立或權限已啟用。
- 在將真實個案資料匯入前，應把程式碼移至私人 Repository，並完成資料庫備份及還原測試。

## MVP 開發次序
1. 先以單一 owner Auth 登入及 RLS 保護資料。
2. 個案 CRUD 與搜尋。
3. 出生資料版本管理。
4. 精確地點／歷史時區解析。
5. Placidus 計算服務與排盤快照。
6. 解盤與推運報告保存。

## SQL migration
使用同目錄的 `supabase/schema.sql`。執行前先建立唯一 owner Auth 帳號，再依 SQL 註解在 Supabase SQL Editor 寫入 owner_profiles。不要在尚未設定 RLS 前存放真實個案資料。
