# 台股看盤網頁原型

類 TradingView 的台股看盤工具，單一 HTML 檔，可直接用手機瀏覽器開啟。

- K 線圖（紅漲綠跌）、日／週／月線
- 技術指標：MA5/20/60、布林通道、KD、MACD、RSI
- 畫線工具：趨勢線、射線、水平線、費波納契回撤、矩形；支援觸控拖曳、點選編輯
- 艾略特波浪自動判讀與進出場提醒（研究用途，不構成投資建議）
- 資料：FinMind 公開 API（token 選填，只存在瀏覽器 localStorage），或匯入 TWSE / FinMind CSV

圖表使用 [TradingView Lightweight Charts](https://www.tradingview.com/lightweight-charts/)（Apache-2.0）。
