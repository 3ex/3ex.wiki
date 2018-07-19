# 介绍
通过了解以下信息，您可以使用3EX提供的API来接入交易平台进行操作
# 认证
3EX使用API key 和 API secret 进行验证，请访问用户中心申请API key 和 API secret
3EX的API请求，除公开的API外都需要使用APIkey 以及 使用secret签名生成的Token
# 访问限制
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
    </script>	

### 获取挂单数据
`<script type="text/JavaScript" src="Int64.js"></script>`
    
    <script type="text/javascript" src="3exSDK.js"></script>
    <script *ype  ="text/javascript">
    sdk = new threeExSDK({ 
    host : "wss://marketinfo.3ex.com/", 
    });  
    sdk.connect();    
	fn.MarketOrder=function(res){
		console.info("挂单数据:",res);
		/*{
			"n":"市场名:币种名",
			"b":[[价格,数量]],	//买单数组
			"s":[[价格,数量]		//卖单数组
			]
			}*/
	};
    </script>	

### 获取成交数据
`<script type="text/JavaScript" src="Int64.js"></script>`
    
    <script type="text/javascript" src="3exSDK.js"></script>
    <script *ype  ="text/javascript">
    sdk = new threeExSDK({ 
    host : "wss://marketinfo.3ex.com/", 
    });  
    sdk.connect();    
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
    </script>	
### 当前分钟K线
`<script type="text/JavaScript" src="Int64.js"></script>`
    
    <script type="text/javascript" src="3exSDK.js"></script>
    <script *ype  ="text/javascript">
    sdk = new threeExSDK({ 
    host : "wss://marketinfo.3ex.com/", 
    });  
    sdk.connect();    
	fn.MarketKLineCurrent=function(res){
		console.log("当前分钟k线:",res);
		/*
		["U市场名:币种名","[[时间戳,开始价格,最后价格,最低价格,最高价格,总额]]"]
		*/
		
	};
    </script>

### 当前币种24小时市场统计
`<script type="text/JavaScript" src="Int64.js"></script>`
    
    <script type="text/javascript" src="3exSDK.js"></script>
    <script *ype  ="text/javascript">
    sdk = new threeExSDK({ 
    host : "wss://marketinfo.3ex.com/", 
    });  
    sdk.connect();    
	fn.MarketWatch24HoursData=function(res){
		console.log("当前币种24小时市场统计:",res);
		/*
		[最高价,最低价,成交量,涨跌百分比,显示名称,最新价, 人民币价值,美金价格,比特币价值]
		*/ 
	};
    </script>

### k线
`<script type="text/JavaScript" src="Int64.js"></script>`
    
    <script type="text/javascript" src="3exSDK.js"></script>
    <script *ype  ="text/javascript">
    sdk = new threeExSDK({ 
    host : "wss://marketinfo.3ex.com/", 
    });  
    sdk.connect();    
	fn.MarketKLine=function(res){
		console.log("k线:",res);
		/*
		[
			{"market":"市场名","coin":"币种名","type":k线类型,"offset_k":k线跨度,"time":k线结束时间戳},
			"[[时间戳,开始价格,最后价格,最低价格,最高价格,总额]]"]
		*/
	};
    </script>

### 24小时市场各币种统计
`<script type="text/JavaScript" src="Int64.js"></script>`
    
    <script type="text/javascript" src="3exSDK.js"></script>
    <script *ype  ="text/javascript">
    sdk = new threeExSDK({ 
    host : "wss://marketinfo.3ex.com/", 
    });  
    sdk.connect();    
	fn.Market24HoursData=function(res){
		console.log("24小时市场各币种统计:",res);
		/*
		{"市场名:币种名":[最高价,最低价,成交量,涨跌百分比,显示名称,最新价, 人民币价值,美金价格,比特币价值]}
		*/
	};
    </script>


# 非公开接口API
3EX的API请求，除公开的API外都需要使用APIkey 以及 使用secret签名生成的Token
### order 普通挂单 

`order 接口入参
{
  Price     单价
  Count     数量
  Market    市场
  Coin      币种
  Type enum (1,2)1买2卖
}
`

### priceorder 限价挂单

`priceorder 接口入参
{
Market    市场
Coin      币种
Type enum (1,2)1买2卖
Amount    总量
}
`
### repealorder 撤销订单 

`priceorder 接口入参
{
Market    市场
Coin      币种
Type enum (1,2)1买2卖
Amount    总量
}
`
### orderlist 订单列表

`Orderlist 接口入参
{
Market    市场
Coin      币种
}
`
### ordersuccesslist 成交订单列表
`Ordersuccesslist 接口入参
{
Page      页码
Offset    需要获取的行数
Market    市场 （非必传）
Coin      币种（非必传）
Type enum (1,2)1买2卖（非必传）
}
`
### repealorder 撤销订单

`Repealorder 接口入参
{
m_id       订单id
}
`
### getbalance 获取余额信息

`getbalance 接口入参`

