公式详解

基本的 + - * / ^(次方) 和 () 括号优先运算，比如：

```
1 + 2 ^ 2 * (1 - 2)

# 结果为 -3
```

获得数据的函数为：

[股票代码][.时间级别][.属性][.指标][.at|.atrange]

股票代码可以省略，省略后表示当前使用的股票

时间级别有天(d/daily)、周(w/weekly)和月(m/monthly)，如果是天的时候，d可以省略不写

属性有开盘价(O/o/open)、收盘价(C/c/close)、最高(H/h/high)、最低(L/l/low)、成交量(V/v/vol)

指标可以不用，目前支持的指标有sma, rsi, wr, cci

`at` 是获取指定的数据点，可以省略不写； `atrange` 是获取指定的范围数据得到一个数组，比如：

```
sh600001.C() # 表示获取股票代码为sh600001的数据最新收盘价

.C(-1) # 表示获取当前股票最新的前一天的收盘价

.open.at(-1, -2) # 表示获取当前股票最新的前1，2两天的收盘价组成一个数组

(.h() - .l())/.o() # 表示最新数据的振幅

avg(.c.atrange(-5, 0)) # 表示1周和最新的收盘价在一起的平均值

.w.c(-1) # 表示周线前一周的收盘价

.c.sma5.at(-1) # 表示日线收盘价均5线前一天的值

count1((.c.atrange(-59, 0) - .c.atrange(-60, -1))/.c.atrange(-60, -1) > 0.05) # 表示最近60天涨幅超过5%的天数

```

更多函数详见代码：[src/src/analysis/math/calc.js](https://github.com/dna2knowledge/sdoke/blob/main/src/src/analysis/math/calc.js) `evaluateFuncCall`