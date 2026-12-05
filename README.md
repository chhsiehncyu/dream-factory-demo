# 童夢製造所示範頁

學生提案「童夢製造所」的示範網頁，提案由直播實驗室 B 組製作。T-Hotel 是飯店的代稱，頁面上的方案尚未販售，價格是提案的建議售價。

## 檔案

- `index.html`：家長頁，一頁式 landing page
- `backoffice.html`：飯店後台示範，成效紀錄，含示範用假資料
- 六張 `halloween-*.jpg` 與 `xmas-*.jpg`：關卡示意圖，直播實驗室 B 組以 AI 生成
- `og.png`：分享連結時顯示的預覽圖
- `iansui-subset.woff2`：標題字型芫荽（Iansui）的子集，依 SIL Open Font License 1.1 授權，授權全文見 `iansui-font-license.txt`。這份授權只適用於字型檔
- 三張 `qr-*.png`：示範用 QR Code

## 說明

頁面加了 noindex 標記，搜尋引擎不會收錄。正式上線時移除 `index.html` 的 `<meta name="robots" content="noindex">`，並改放在飯店官方網域。

預約詢問表單不會送出資料。試算、關卡作答與表單的操作紀錄只存在使用者自己的瀏覽器。

本頁程式在 AI 輔助下製作，由作者審閱後上傳。
