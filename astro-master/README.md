# 星盤大師 MVP v0.1

本目錄是獨立於 JOANNA SPACE 預約系統的第一階段原型。

## 目前功能
- 年／月／日三欄數字輸入。
- 時／分兩欄 24 小時制輸入。
- 即時日期、閏年與時間範圍驗證。
- 個案資料新增、搜尋、改名、備註、查看與刪除。
- 使用瀏覽器 localStorage 保存資料。

## 重要限制
- 目前尚未連接地理編碼、歷史時區資料、Swiss Ephemeris 或後端資料庫。
- 不會生成星盤度數、宮頭或相位；避免以近似算法冒充精確排盤。
- localStorage 僅保存在目前瀏覽器／裝置，清除網站資料會遺失，不適用於正式客戶資料。
- 尚未確認 Netlify Site／Build 設定，也未部署。

## Netlify 原型部署建議
建立獨立 Netlify Site，連接此 GitHub repository，Base directory 設為 `astro-master`，Publish directory 設為 `.`，Build command 留空。這是建議設定，尚未實際部署或驗證。

## 下一階段阻斷項
1. 確認 Swiss Ephemeris 授權路徑。
2. 接入可固定版本的星曆計算引擎。
3. 接入城市地理編碼及 IANA 歷史時區解析。
4. 建立後端 API 與持久化資料庫。
5. 建立對照案例、精度與重現性測試。
