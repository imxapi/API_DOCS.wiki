# REST_api_reference

>
API Reference
>

`建议在header中设置user agent为`

```
User-Agent': 'Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.71 Safari/537.36'
``` 

>
接口列表
>

| 接口名称 | 请求地址 | 请求描述 | 是否需要 `Access Key`|
| -------- | -------- |-------- |-------- |
| 市场行情   | <a href="#api/v1/coin_matching">`GET` api/v1/coin_matching</a> |获取所有币对 |  ✖ |
| 市场行情   | <a href="#api/v1/kline">`GET` api/v1/kline</a> |获取币对K线 |  ✖ |
| 市场行情   | <a href="#api/v1/transaction/realtimeDone">`GET` api/v1/transaction/realtimeDone</a> |实时成交数据 |  ✖ |
| 市场行情   | <a href="#api/v1/ticker">`GET` api/v1/ticker</a> |获取单个币对行情|  ✖ |
| 市场行情   | <a href="#api/v1/ticker_all">`GET` api/v1/ticker_all</a> |获取所有币对行情|  ✖ |
| 市场行情   | <a href="#api/v1/getLatestPrice">`GET` api/v1/getLatestPrice</a> |获取指定币种的最新成交价 |  ✔ |
| 市场行情   | <a href="#api/v1/transactionRate">`GET` api/v1/transactionRate</a> |币对费率 |  ✖ |
| 交易品种信息   | <a href="#api/v1/currencyList">`GET` api/v1/currencyList</a> | 在用币种列表|  ✖ |
| 用户信息   | <a href="#api/v1/currencyBalance">`GET` api/v1/currencyBalance</a> | 获取用户指定币种的余额信息 |  ✔ |
| 交易   | <a href="#api/v1/transaction/limit">`POST` api/v1/transaction/limit</a> | 限价交易|  ✔ |
| 交易   | <a href="#api/v1/transaction/now">`POST` api/v1/transaction/now</a> | 市价交易|  ✔ |
| 交易   | <a href="#api/v1/transaction/back">`POST` api/v1/transaction/back</a> | 撤单|  ✔ |
| 委托   | <a href="#api/v1/transaction/current">`GET` api/v1/transaction/current</a> | 当前委托|  ✔ |
| 委托   | <a href="#api/v1/transaction/history">`GET` api/v1/transaction/history</a> | 历史委托|  ✔ |
| 委托   | <a href="#api/v1/transaction/info">`GET` api/v1/transaction/info</a> | 获取委托详情|  ✔ |
| 委托   | <a href="#api/v1/transaction/buy_sell_queue">`GET` api/v1/transaction/buy_sell_queue</a> | 获取买卖盘队列数据 |  ✖ |

### <a name="api/v1/coin_matching">`GET` `获取所有币对` api/v1/coin_matching </a>

- 请求参数:

`暂无`

- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
| id | Numeric | 币对ID |
| pageIdentifier | String | 币的英文简写|
| matchcoins.id | String | id |
| matchcoins.eid | String | eid |
| matchcoins.isMain | String | 平台主流币 |
| matchcoins.isLabel | String | 是否有标签 |
| matchcoins.labelText | String | 标签文本 |
| matchcoins.pageIdentifier | String | 币种的英文缩写 |
| matchcoins.matchcoin_id | String | matchcoin_id |
| matchcoins.price | String | 币种最新价格 |
| matchcoins.updown | String | 币种升值百分比 |
| matchcoins.hour24 | String | 币种24小时均价 |
| matchcoins.high | String | 币种最高价 |
| matchcoins.low | String | 币种最低价 |
| matchcoins.count_decimals | String | 币种精度 |
| matchcoins.market_min_price | String | 币种市场最低价 |
| matchcoins.market_min_count | String | 币种市场最少数量 |

- 返回json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": [
        {
            "id": 8,
            "pageIdentifier": "USD.T",
            "eid": "jya7ma",
            "matchcoins": [
                {
                    "id": 12,
                    "isMain": 0,
                    "isLabel": 0,
                    "labelText": "",
                    "pageIdentifier": "IMX",
                    "matchcoin_id": 19,
                    "price": "0.5100",
                    "high": "0.0000",
                    "low": "0.0000",
                    "updown": "0.00",
                    "hour24": "0.00",
                    "cny": "3.34",
                    "decimals": 4,
                    "count_decimals": 2,
                    "market_min_price": "1.000000000000000000",
                    "market_min_count": "1.000000000000000000"
                }
            ]
        }
    ]
}
```
### <a name="api/v1/kline">`GET` `获取币对K线` api/v1/kline </a>

- 请求参数:

| 字段	|类型	|描述 | 取值范围 |
| -------- | -------- |-------- |-------- |
|matchcoin_id	| Number	| 币对ID| |
|time_type	| Number	| k线时间类型 | `1,5,15,30,60,240,D,W,M`|

- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
| time | TIMESTAMP | k线时间|
| amount | Float | 成交量|
| count | DECIMAL | 成交笔数|
| open | DECIMAL | 开盘价|
| close | DECIMAL | 收盘价|
| low | DECIMAL | 最低价|
| high | DECIMAL | 最高价|
| volume | DECIMAL | 成交额|

- 返回json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": [
        {
            "time": 1522540800000,
            "amount": "46950.00000000",
            "count": 1570,
            "open": 108,
            "close": 108,
            "low": 100,
            "high": 120,
            "volume": "5155195.00000000"
        }
    ]
}
```

### <a name="api/v1/transaction/realtimeDone">`GET` `实时成交数据` api/v1/transaction/realtimeDone </a>

- 请求参数:

| 字段	|类型	|描述 | 取值范围 |
| -------- | -------- |-------- |-------- |
|matchcoin_id	| Number	| 币对ID| 必传 |

- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
| time | TIMESTAMP | k线时间|
| in_out | BOOL | 买/卖 |
| price | DECIMAL | 价格|
| count | DECIMAL | 数量|

- 返回json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": [
        {
            "time": "03:48:56",
            "in_out": false,
            "price": 1,
            "count": 21
        }
    ]
}
```

### <a name="api/v1/ticker">`GET` `获取单个币对行情` api/v1/ticker </a>

- 请求参数:

| 字段	|类型	|描述 | 取值范围 |
| -------- | -------- |-------- |-------- |
|matchcoin_id	| Number	| 对币ID | 必传| 

- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
| high | String | 最高价 |
| last | String | 最新价 |
| low | String | 最低价 |
| vol | String | 24小时均价 |
| buy | String | 买价格 |
| sell | String | 卖价格 |

- 返回json:

```json
{
    "status": {
        "code": "200",
        "message": "success"
    },
    "data": {
        "high": "0.0642",
        "last": "0.0642",
        "low": "0.0642",
        "vol": 20.58,
        "buy": 0.0009,
        "sell": 0.001
    }
}
```

### <a name="api/v1/ticker_all">`GET` `获取所有币对行情` api/v1/ticker_all </a>

- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
| date | Int | 时间戳 |
| ticker | Object |  |
| ticker.symbol | String | 币对名称 |
| ticker.high | String | 最高价 |
| ticker.last | String | 最新价 |
| ticker.low | String | 最低价 |
| ticker.vol | Float | 24小时均价 |
| ticker.buy | Float | 买价格 |
| ticker.sell | Float | 卖价格 |
| ticker.change | Float | 变动价格 |

- 返回json:

```json
{
  "date": 1539743949,
  "ticker": [
    {
      "symbol": "eth_usdt",
      "high": "216.54",
      "last": "215.65",
      "low": "211.87",
      "vol": 12437.03,
      "buy": 215,
      "sell": 215.74,
      "change": 1.17
    }
  ]
}
```

### <a name="api/v1/currencyList">`GET` `在用币种列表` api/v1/currencyList </a>

- 请求参数:

暂无

- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
| id | Numeric | id |
| eid | String | eid |
| pageIdentifier | String | 币种的英文缩写 |
| prop_balance | String | 提币的个数限制 |
| fullName | String | 币种的英文全称 |
| isWallet | Numeric | 是否支持钱包交易（提币充币） |
| isLabel | String | 提币是否需要标签值 |
| propFixed | Numeric | 提币的手续费是否固定 |
| prop_max_balance | DECIMAL | 提币的个数最大限制 |
| propCost | DECIMAL | 提币手续费用 |
| propMaxCost | DECIMAL | 提币最大手续费用 |
| displayNum | Numeric | 显示的小数点位数 |
| zhName | String | 币种的中文全称 |
| sort | String | 排序 |
| labelText | String | 标签内容 |

- 返回json:

```json
{
    "status": {
        "code": 200,
        "message": "Success"
    },
    "data": [
        {
            "id": 9,
            "pageIdentifier": "ETH",
            "fullName": "Ethereum",
            "isWallet": 0,
            "min_deposit_count": "0.000000",
            "limit_max_count": "1.000000000000000000",
            "limit_min_count": "1.000000000000000000",
            "fee": "0.000000000000000000",
            "displayNum": 8,
            "zhName": "以太坊",
            "coin_promting": null,
            "sort": 3,
            "isLabel": 0,
            "labelText": "",
            "eid": "79ek2e"
        }
    ]
}
```

### <a name="api/v1/getLatestPrice">`GET` `获取指定币种的最新成交价` api/v1/getLatestPrice </a>

- 请求参数:

| 字段	|类型	|描述 | 取值范围 |
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| 必传 |
|currency_id	| Number	| 币对ID| 必传 |

- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
| data | DECIMAL | 成交单价价格|

- 返回json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": 975350
}
```

### <a name="api/v1/transactionRate">`GET` `币对费率` api/v1/transactionRate </a>

- 请求参数:

`无`

- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
| lodging_fee | FLOAT | 挂单手续费 |
| eatalone_fee | FLOAT | 吃单单手续费 |
| mId | String | 主币ID |
| cId | String | 对币ID |
| currency_main.id | Numeric | 主币ID |
| currency_main.pageIdentifier | String | 主币币种的英文缩写 |
| currency.id | Numeric | 对币ID |
| currency.pageIdentifier | String | 对币币种的英文缩写 |

- 返回json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": [
        {
            "lodging_fee": 0,
            "eatalone_fee": 0,
            "mId": 8,
            "cId": 9,
            "currency_main": {
                "id": 8,
                "pageIdentifier": "USDT"
            },
            "currency": {
                "id": 9,
                "pageIdentifier": "ETH"
            }
        }
    ]
}

```

### <a name="api/v1/currencyBalance">`GET` `获取用户指定币种的余额信息` api/v1/currencyBalance </a>

- 请求参数:

| 字段	|类型	|描述 | 取值范围 |
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| 必传 |
|currency_id	| Number	| 币对ID| 必传 |

- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
| balance | DECIMAL | 可用余额 |
| lock_balance | DECIMAL | 冻结资金 |
| balance_total | DECIMAL | 钱包总额 |
| fee | DECIMAL | 提币手续费 |
| currency | Object | 币种信息 |

- 返回json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": {
        "balance": "848960.382447940000000000",
        "lock_balance": "649999.499905000000000000",
        "currency_id": 1,
        "balance_total": "1498959.882352940000000000",
        "currency": {
            "id": 1,
            "fee": "1.000000000000000000",
            "limit_max_count": "1.000000000000000000",
            "limit_min_count": "1.000000000000000000",
            "displayNum": 8,
            "min_deposit_count": "10.000000",
            "eid": "74v9je"
        }
    }
}
```

### <a name="api/v1/transaction/limit">`POST` `限价交易` api/v1/transaction/limit </a>

- 请求参数:

| 字段	|类型	|描述 | 取值范围 |
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| 必传 |
|matchcoin_id	|Number	| 币对ID|必传|
|type	|String	| 买卖(buy 或 sell)|必传|
|price	|Number	| 价格(主币)|必传|
|count	|Number	| 数量(对币)|必传|
- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
|data	| String	|订单ID|

- 返回json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": "ddd"
}
```

### <a name="api/v1/transaction/now">`POST` `市价交易` api/v1/transaction/now </a>

- 请求参数:

| 字段	|类型	|描述 | 取值范围 |
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| 必传 |
|matchcoin_id	| Number	| 币对ID | 必传| 
|type	| String	| 买卖 | buy/sell |
|amount	| Number	| 交易额|数量 |

- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
|data	| String	|订单ID|

- 返回json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": "ddd"
}
```

### <a name="api/v1/transaction/back">`POST` `撤单` api/v1/transaction/back </a>

- 请求参数:

| 字段	|类型	|描述 | 取值范围 |
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| 必传 |
|transaction_eid	| Number	| 订单ID | 必传| 

- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
|data	| BOOL	|撤单结果|

- 返回json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": true
}
```

### <a name="api/v1/transaction/current">`GET` `当前委托` api/v1/transaction/current </a>

- 请求参数:

| 字段	|类型	|描述 | 取值范围 | 
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| 必传 |
|matchcoin_id	| Number | 币对ID|不为空时只获取当前币对,空时所有币对|
|page	| Number | 页码 |默认 1|
|perpage	| Number | 每页显示数量 |默认 5|

- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
| amount | Numeric |委托总额|
| wait_amount | String |未成交量|
| created_at | String |创建时间|
| price | String |价格|
| matchcoin | String |币对信息|
| count | String |委托量|
| done_amount | String |成交量|
| type | String |1 买 0 卖|
| eid | String |撤单eid|

- 返回json:

```json
{
  "status" : {
    "message" : "success",
    "code" : 200
  },
  "data" : [
    {
      "amount" : "180.00000000",
      "wait_amount" : 100,
      "created_at" : "2018-03-16 08:48:58",
      "price" : "1.80000000",
      "matchcoin" : "BCH/ETH",
      "count" : "100.00000000",
      "done_amount" : 0,
      "type" : 1,
      "eid" : "dap37e"
    }
  ]
}
```

### <a name="api/v1/transaction/history">`GET` `历史委托` api/v1/transaction/history </a>

- 请求参数:

| 字段	|类型	|描述 | 取值范围 | 
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| 必传 |
|datetype	|Number	| 时间类型|0:当日,1:一周,2:一个月,3:三个月,4:自定义起始时间|
|matchcoin_id	|Number	 | 币对ID|可选,默认所有|
|status	|Number	 | 成交类型|可选,默认所有,1:只显示已成交|
|startdate	|String	 | 开始时间|datetype:4时,必填|
|enddate	|String	 | 结束时间|datetype:4时,必填|
|page	|Number	 | 页码| 默认1|
|perpage	|Number	 | 每页显示数量| 默认5|

- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
| created_at | date | 创建时间 |
| matchcoin | Numeric | 121 |
| type | Numeric | 1:买,0:卖 |
| price | Numeric/String| 价格,为0时,显示`市价`两个字 |
| count | Numeric | 委托量,为0时,显示`市价`两个字 |
| amount | Numeric | 委托总额,为0时,显示`市价`两个字 |
| done_count | Numeric | 已成交总量 |
| done_amount | Numeric | 已成交总额 |
| wait_amount | Numeric | 未成交 |
| avg_price | Numeric | 成交均价 |
| status | Numeric | `0:委托中,1:已成交,-1:已撤销,-2:市价交易失败` |

- 返回json:

```json
{
	"status": {
		"code": 200,
		"message": "success"
	},
	"data": [{
		"created_at": "2018-03-16 06:17:10",
		"matchcoin": "USD.T/ETH",
		"type": 1,
		"price": "1.02000000",
		"count": "10.00000000",
		"amount": "10.20000000",
		"done_count": "10",
		"done_amount": 10,
		"wait_amount": 0,
		"avg_price": 1.02,
		"status": 1
	}]
}
```

### <a name="api/v1/transaction/info">`GET` `获取委托详情` api/v1/transaction/info </a>

- 请求参数:

| 字段	|类型	|描述 | 取值范围 | 
| -------- | -------- |-------- |-------- |
|`Header` Authorization	| String	| Bearer token| 必传 |
|transaction_eid	|String	 | 委托EID|必传|

- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
| created_at | Numeric | 创建时间 |
| matchcoin | String | 币对信息 |
| type | Numeric | 类型 |
| price | Numeric | 成交价格 |
| count | Numeric | 成交数量 |
| amount | Numeric | 金额 |
| done_count | Numeric | 成交数量 |
| done_amount | Numeric | 成交金额 |
| wait_amount | Numeric | 等待成交金额 |
| avg_price | Numeric | 平均价格 |
| status | Numeric | 状态 |
| detail.created_at | String | 创建时间 |
| detail.matchcoin | String | 币对信息 |
| detail.type | String | 类型 |
| detail.price | String | 成交价格 |
| detail.count | String | 成交数量 |
| detail.total | String | 成交总额 |
| detail.service | String | 手续费 |
| detail.pts | String | 点卡抵扣 |

- 返回json:

```json
{
    "status": {
        "code": 200,
        "message": "success"
    },
    "data": {
        "created_at": "2018-05-27 09:18:08",
        "matchcoin": "USDT/BTC",
        "type": 0,
        "price": "90.000000000000000000",
        "count": 100,
        "amount": 9000,
        "done_count": "14.0444",
        "done_amount": "1263.9996",
        "wait_amount": 85.9556,
        "avg_price": "90.0002",
        "status": 0,
        "detail": [
            {
                "created_at": "2018-05-27 09:18:08",
                "matchcoin": "USDT/BTC",
                "type": 0,
                "price": "90.000000000000000000",
                "count": "4.000000000000000000",
                "total": "360.000000000000000000",
                "service": "0.360000000000000000",
                "pts": "0.000000000000000000"
            }
        ]
    }
}
```

### <a name="api/v1/transaction/buy_sell_queue">`GET` `获取买卖盘队列数据` api/v1/transaction/buy_sell_queue </a>

- 请求参数:

| 字段	|类型	|描述 | 取值范围 | 
| -------- | -------- |-------- |-------- |
|matchcoin_id	| Number	| 币对ID |必传|

- 返回参数:

| 字段	|类型	|描述 |
| -------- | -------- |-------- |
| buy_queues | Object | 买盘 |
| buy_queues.count | Numeric | 买盘数量 |
| buy_queues.price | Numeric | 价格 |
| sell_queues | Object | 卖盘 |
| sell_queues.count | Numeric | 卖盘数量 |
| sell_queues.price | Numeric | 价格 |

- 返回json:

```json
{
  "status": {
    "code": "200",
    "message": "success"
  },
  "data": {
    "buy_queues": [
      {
        "price": 0.5,
        "count": 10
      },
      {
        "price": 0.001,
        "count": 9
      }
    ],
    "sell_queues": [
      {
        "price": 2,
        "count": 1
      }
    ]
  }
}
```


