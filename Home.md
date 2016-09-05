Welcome to the JQuant wiki!

# changelog

### 0.2

* 股票数据接口统一返回`StockDataParseException`，client更容易判断解析数据是否正常。
* 股票数据统一从同花顺获取，个别类别数据同花顺不提供，或者提供的数据不够全面的从其他数据源获取。

### 0.1(2016.08.11)

Features:

* `Provider`支持股票基本数据获取，包括日线、分钟、实时、逐笔、财报、龙虎榜、研报、分红数据的获取。
* `Indicators`提供常用指标运算，包括sma，ema，macd、boll，kdj，rsi等指标。
* `StrategyUtils`常用策略
* `StockList`支持orderby、blacklist、filter、condition等接口对股票列表进行筛选。

Bugfixes:

Performance: