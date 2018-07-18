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
