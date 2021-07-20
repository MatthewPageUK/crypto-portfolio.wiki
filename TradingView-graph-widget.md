The TradingView graph widget is a handy way to display current and historical price information quickly in page.

## Various widgets

https://uk.tradingview.com/widget/

## Advanced chart options

https://uk.tradingview.com/widget/advanced-chart/

## Widget code as of 20 July 2021

```
<!-- TradingView Widget BEGIN -->
<div class="tradingview-widget-container">
  <div id="tradingview_6c826"></div>
  <div class="tradingview-widget-copyright"><a href="https://uk.tradingview.com/symbols/BTCGBP/?exchange=COINBASE" rel="noopener" target="_blank"><span class="blue-text">BTCGBP Chart</span></a> by TradingView</div>
  <script type="text/javascript" src="https://s3.tradingview.com/tv.js"></script>
  <script type="text/javascript">
  new TradingView.widget(
  {
  "width": 980,
  "height": 610,
  "symbol": "COINBASE:BTCGBP",
  "interval": "D",
  "timezone": "Etc/UTC",
  "theme": "light",
  "style": "1",
  "locale": "uk",
  "toolbar_bg": "#f1f3f6",
  "enable_publishing": false,
  "container_id": "tradingview_6c826"
}
  );
  </script>
</div>
<!-- TradingView Widget END -->
```

## Required fields to show the widget

Symbol pair - BTCGBP
Exchange - COINBASE

## Issues

TradingView does not have an API for data validation. The user will have to go and look on TradingView to find the pair and exchange they want to show.


