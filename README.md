# 台股看盤網頁原型

類 TradingView 的台股看盤工具，單一 HTML 檔，可直接用手機瀏覽器開啟。

- K 線圖（紅漲綠跌）、日／週／月線
- 技術指標：MA5/20/60、布林通道、KDJ（預設 9,6,3，可調）、MACD、RSI
- 畫線工具：趨勢線、射線、水平線、費波納契回撤、矩形；支援觸控拖曳、點選編輯
- 艾略特波浪自動判讀：推動波 1-5、A-B-C 修正（並列另一種數法）、ATR 自動門檻、收盤價轉折與重疊容許選項（研究用途，不構成投資建議）
- 自選清單：資料快取在手機（IndexedDB），之後只補抓新日期，每檔每次只花 1 次 API 額度
- 期貨：TX 台指期、MTX 小台、TMF 微台（一般盤、每日取成交量最大的單月合約接成連續 K 線）
- 資料：FinMind 公開 API（token 選填，只存在瀏覽器 localStorage），或匯入 TWSE / FinMind CSV

圖表使用 [TradingView Lightweight Charts](https://www.tradingview.com/lightweight-charts/)（Apache-2.0）。
