帥帥哥咖啡坊網站｜GitHub Pages 上架說明

檔案：
- index.html：網站首頁
- logo.svg：專屬咖啡杯標誌

上架方式：
1. 在 GitHub 建立 Public repository（例如 coffee-shop）。
2. 將 index.html 與 logo.svg 一起上傳到 repository 最外層（root）。
3. Settings → Pages → Deploy from a branch。
4. Branch 選 main，資料夾選 /(root)，按 Save。
5. 等待部署完成後，開啟 GitHub Pages 顯示的網址。

正式上線前請修改 index.html：
1. 搜尋 NT$ 100、NT$ 130、NT$ 150，改成實際售價。
2. 搜尋「請填入」，補上店址、營業時間、電話及社群資訊。
3. 在檔案底部搜尋 const shopAddress = ""; 將雙引號內填入完整店址。
   例如：const shopAddress = "高雄市○○區○○路100號";
   儲存後 Google 地圖會自動顯示。

照片使用 Unsplash 線上示範照片，網站需連網才能載入。
菜單品項與價格目前是示範資料，並非店家已確認售價。
