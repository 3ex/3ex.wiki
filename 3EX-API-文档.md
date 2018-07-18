# 介绍
通过了解以下信息，您可以使用3EX提供的API来接入交易平台进行操作
# 认证
3EX使用API key 和 API secret 进行验证，请访问用户中心申请API key 和 API secret
3EX的API请求，除公开的API外都需要使用APIkey 以及 使用secret签名生成的Token
#访问限制
每秒10次
# Token/secret签名
例子：
下方为对一个非公开的接口请求的例子

`https://api.3ex.com/api/{method}?apikey={apikey}&timestamp={timestamp}&parameters&token={token}`

然后需要对

`/api/{method}?apikey={apikey}&timestamp={timestamp}&parameters   +  API secret`

这部分进行MD5加密1次从而得到token
# 说明
method：调用方法
timestamp：时间戳，需要和服务器之间的时间相差小于20秒
所有的参数链接，都为小写字母
# 公开接口
### 查询服务器时间
`https://api.3ex.com/api/getservertime`
### 查询可用交易对
`https://api.3ex.com/api/ pairlist`
# 行情
行情是一个完全公开的api，当前只提供了WebSocket的api。在使用前请引用"Int64.js"和3exSDK.js"文件
下方例子提供以下API
###  订阅特定币种信息

### 订阅特定职场所有币种24小时信息

### 获取K线信息
### 获取挂单数据
### 获取成交数据
### 当前分钟K线


# 非公开接口API
3EX的API请求，除公开的API外都需要使用APIkey 以及 使用secret签名生成的Token
### order 普通挂单 

`order接口入参
{
Price     //单价
Count     //数量
Market    //市场
Coin      //币种
Type enum //(1,2)1买2卖
}
`
### priceorder 限价挂单

`priceorder 接口入参
{
Market    //市场
Coin      //币种
Type enum //(1,2)1买2卖
Amount    //总量
}
`
### repealorder 撤销订单 

`priceorder 接口入参
{
Market    //市场
Coin      //币种
Type enum //(1,2)1买2卖
Amount    //总量
}
`
### orderlist 订单列表

`Orderlist 接口入参
{
Market    //市场
Coin      //币种
}
`
### ordersuccesslist 成交订单列表
`Ordersuccesslist 接口入参
{
Page      //页码
Offset    //需要获取的行数
Market    //市场 （非必传）
Coin      //币种（非必传）
Type enum //(1,2)1买2卖（非必传）
}
`
### repealorder 撤销订单

`Repealorder 接口入参
{
m_id       //订单id
}
`
### getbalance 获取余额信息

`getbalance 接口入参`

