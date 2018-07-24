# 介绍
通过了解以下信息，您可以使用3EX提供的API来接入交易平台进行操作
# 认证
访问需验证身份的接口需要：

3EX使用API key 和 API secret 进行验证，请访问用户中心申请API key 和 API secret

并使用API secret对传递`QUERY_STRING`进行签名。
# 访问限制
每秒10次
# HTTP接口method列表

深色字体method表示接口提供给公网不需API key 与 API secret 签名 TOKEN 验证
> * _order 限价挂单_
> * _orderlist 委托订单列表_
> * _priceorder 市价挂单_
> * _repealorder 撤销挂单_
> * _getbalance 获取用户余额_
> * _ordersuccesslist 成功交易列表_
> * **getservertime 获取服务器时间戳**
> * **pairlist 交易对列表**
> * **coinlist 币种列表**

# 定义与Token签名方式

`HOST`: `https://api.3ex.com`

`QUERY_STRING`: `/api/{method}?apikey={apikey}&timestamp={timestamp}&parameters`

`Token `: `MD5(QUERY_STRING + API secret)`

完整请求URI:

`https://api.3ex.com/api/{method}?apikey={apikey}&timestamp={timestamp}&parameters&token={token}`

# 例子

请求挂单接口

method : `order` 

api key : `u2CBrhpnMBKhfGAsWvCw`

api secret : `TVE63QUT8JJE8YRZHO7TZHPFCZUVVNXZ5JZGEIJJ`

timestamp : `1532424365`

market : `BTC`

coin : `ETH`

price : `0.05873`

count : `1.173`

type : `1`

得到 `QUERY_STRING`

`/api/order?apikey=u2CBrhpnMBKhfGAsWvCw&timestamp=1532424365&market=btc&coin=eth&price=0.05873&count=1.173&type=1`

`MD5(QUERY_STRING + api secret)`得到 `token`

3db176fc607995309ed95fe6562d93da

得到完成`REQUEST_URI`

`https://api.3ex.com/api/order?apikey=u2CBrhpnMBKhfGAsWvCw&timestamp=1532424365&market=btc&coin=eth&price=0.05873&count=1.173&type=1&token=3db176fc607995309ed95fe6562d93da`


# 说明

method：调用方法

timestamp：时间戳，需要和服务器之间的时间相差小于20秒

所有的参数链接，都为小写字母
# 公开接口
### 查询服务器时间

`https://api.3ex.com/api/getservertime`

### 查询可用交易对

`https://api.3ex.com/api/pairlist`

# 行情

行情是一个完全公开的api，当前只提供了WebSocket的api。WebSocket协议是基于TCP的一种新的网络协议。它实现了客户端与服务器之间在单个 tcp 连接上的全双工通信，由服务器主动发送信息给客户端，减少了频繁的身份验证等不必要的开销。服务器不再是被动的接到客户端的请求后才返回数据，而是有了新数据后主动推送给客户端。WebSocket 只支持行情查询，交易接口将在后续提供.

# 请求与订阅说明
## 1.访问地址

行情请求地址为：wss://marketinfo.3ex.com

## 2.数据包描述:

	数据会以2进制流方式传输, 每次上行及下行数据都包含一个特定包头格式:
		uint32	pkglength;		
		uint32	uri;		
		uint16   reserved;

	pkglength:包尺寸(32字节),是指发送的数据包的总长度
	url:命令id(32字节),用于描述内容数据的目的.前16位为固定id(100),后16位为详细命令id
		protocol.svid = {
    			SVID_ALL : 0,
			SVID_MARKET : 100,
 		};

    protocol.uri = {
    PMarketPing_uri		: protocol.svid.SVID_MARKET << 16 | 1,	//心跳
    PMarketSubInfo_uri	: protocol.svid.SVID_MARKET << 16 | 2,	//请求订阅某市场的某币种
    PMatchSuccessInfo_uri	: protocol.svid.SVID_MARKET << 16 | 3,	//下发的成交信息
    PMarketOrder_uri		: protocol.svid.SVID_MARKET << 16 | 4,	//下发的挂单数据
    PMarket24HoursData_uri	: protocol.svid.SVID_MARKET << 16 | 5,	//下发的24小时币种变化
    PMarketKLine_uri			: protocol.svid.SVID_MARKET << 16 | 6,	//请求k线
    PMarketKLineRes_uri		: protocol.svid.SVID_MARKET << 16 | 7,	//返回k线数据
    PMarketKLineCurrent_uri	: protocol.svid.SVID_MARKET << 16 | 8,	//当前分钟k线变化
    PMarketOptional_uri		: protocol.svid.SVID_MARKET << 16 | 9,	//请求24小时币种变化
    PMarketWatch24HoursData_uri : protocol.svid.SVID_MARKET << 16 | 10, //当前订阅的市场币种的24小时数据
    };
	reserved:保留字段(16字节)


## 3.交互命令

	所有发送的字符串都需要在字符串流之前以16位字符存储字符串长度.

### 1.	心跳. 客户端需要每隔30秒向服务器发送一次心跳,如果距离上一次心跳60秒没有收到新的心跳包,服务器将断开连接

    uint32	client_ts; 客户端时间戳

### 2.	订阅特定币种信息. 订阅成功后,下发该币种的挂单数据,成交数据,当前币种24小时市场统计数据

    string market; 市场名称
    string coin;	币种名称

### 3.	订阅特定职场所有币种24小时信息, 订阅成功后,下发特定市场中所有币种的24小时市场统计数

    string market; 市场名称

### 4.	获取K线信息

    string market; 市场名称
    string coin; 币种名称
    uint16 type; k线类型 1:分时图, 2:分钟线, 3:小时线, 4:日线 , 5:周线
    uint16 offset; k线跨度 分钟线(1,5,15,30), 小时线(1,2,4,6,12),日线和周线(1)
    uint32 time; k线结束时间戳 0:当前时间


### 5.	服务器下发挂单数据

    String: {
			"n":"市场名:币种名",
			"b":[[价格,数量]],		//买单数组
			"s":[[价格,数量]		//卖单数组
			]
			}

### 6.	服务器下发成交数据
    String: [
			[
				价格,
				数量,
				时间戳,
				买卖类型(1买2卖)
			]
		]

### 7.	服务器下发当前币种24小时市场统计

    String: [最高价,最低价,成交量,涨跌百分比,显示名称,最新价, 人民币价值,美金价格,比特币价值]

### 8.	服务器下发当前分钟k线

    string  市场币种名称
    string: [最高价,最低价,成交量,涨跌百分比,显示名称,最新价, 人民币价值,美金价格,比特币价值]

### 9.	服务器下发K线信息

    string market; 市场名称
    string coin; 币种名称
    uint16 type; k线类型 1:分时图, 2:分钟线, 3:小时线, 4:日线 , 5:周线
    uint16 offset; k线跨度 分钟线(1,5,15,30), 小时线(1,2,4,6,12),日线和周线(1)
    uint32 time; k线结束时间戳
    String: [[时间戳,开始价格,最后价格,最低价格,最高价格,总额]]

# 代码示例:

    在使用前请引用"Int64.js"和3exSDK.js"文件
    下方例子提供以下API
###  订阅特定币种信息

    <script type="text/JavaScript" src="Int64.js"></script>
    <script type="text/javascript" src="3exSDK.js"></script>
    <script *ype  ="text/javascript">
    sdk = new threeExSDK({ 
    host : "wss://marketinfo.3ex.com/", 
    });  
    sdk.connect();  
    sdk.subInfo('USDT', 'BTC'); 	//订阅特定币种信息
					//参数
 					//market: 市场名称
					//coin:	币种名称
					//
  					//订阅成功后,下发该币种的挂单数据,成交数据,当前币种24小时市场统计数据

     //获取到挂单数据
     fn.MarketOrder=function(res){
		console.info("挂单数据:",res);
		/*{
			"n":"市场名:币种名",
			"b":[[价格,数量]],	//买单数组
			"s":[[价格,数量]		//卖单数组
			]
			}*/
	};

     //获取到成交数据
     fn.MatchSuccessInfo=function(res){
		console.info("成交数据:",res);
		/*
		[
			[
				价格,
				数量,
				时间戳,
				买卖类型(1买2卖)
			]
		]
		*/
	};


    //当前币种24小时市场统计
    fn.MarketWatch24HoursData=function(res){
		console.log("当前币种24小时市场统计:",res);
		/*
		[最高价,最低价,成交量,涨跌百分比,显示名称,最新价, 人民币价值,美金价格,比特币价值]
		*/ 
	};
    </script>

### 订阅特定职场所有币种24小时信息

    <script type="text/JavaScript" src="Int64.js"></script>
    <script type="text/javascript" src="3exSDK.js"></script>
    <script *ype  ="text/javascript">
    sdk = new threeExSDK({ 
    host : "wss://marketinfo.3ex.com/", 
    });  
    sdk.connect();    
    sdk.subMarketInfo('USDT');	//订阅特定市场的所有币种24小时统计信息
				//参数
				//market: 市场名称
				//
				//订阅成功后,下发特定市场中所有币种的24小时市场统计数据

    //获取的24小时市场各币种统计
    fn.Market24HoursData=function(res){
		console.log("24小时市场各币种统计:",res);
		/*
		{"市场名:币种名":[最高价,最低价,成交量,涨跌百分比,显示名称,最新价, 人民币价值,美金价格,比特币价值]}
		*/
	};
    </script>

### 获取K线信息

    <script type="text/JavaScript" src="Int64.js"></script>
    <script type="text/javascript" src="3exSDK.js"></script>
    <script *ype  ="text/javascript">
    sdk = new threeExSDK({ 
    host : "wss://marketinfo.3ex.com/", 
    });  
    sdk.connect();    
	sdk.klineInfo('USDT', 'BTC', 2, 1, 0); 	//获取k线信息
						//参数
						//market: 市场名称
						//market: 市场名称
						//coin:	币种名称
						//type: k线类型 1:分时图, 2:分钟线, 3:小时线, 4:日线 , 5:周线
						//offset: k线跨度 分钟线(1,5,15,30), 小时线(1,2,4,6,12), 日线和周线(1)
						//time: k线结束时间戳 0:当前时间
						//
						//返回k线信息
  
    //当前分钟K线
    fn.MarketKLineCurrent=function(res){
		console.log("当前分钟k线:",res);
		/*
		["U市场名:币种名","[[时间戳,开始价格,最后价格,最低价格,最高价格,总额]]"]
		*/
		
	};
    </script>	




# 非公开接口API
3EX的API请求，除公开的API外都需要使用APIkey 以及 使用secret签名生成的Token
### order 普通挂单 

order 接口入参

  `price     单价`

  `count     数量`

  `market    市场`

  `coin      币种`

  `type enum (1,2)1买2卖`

### priceorder 限价挂单

priceorder 接口入参

`market    市场`

`coin      币种`

`type enum (1,2)1买2卖`

`amount    总量`

### orderlist 订单列表

orderlist 接口入参

  `market  :  市场`

  `coin  :  币种`


### ordersuccesslist 成交订单列表
ordersuccesslist 接口入参

`page      页码`

`offset    需要获取的行数`

`market    市场 （非必传）`

`coin      币种（非必传）`

`type enum (1,2)1买2卖（非必传）`


### repealorder 撤销订单

repealorder 接口入参

`m_id   ：  订单id`

### getbalance 获取余额信息

`getbalance 接口入参`
不需要其他参数
