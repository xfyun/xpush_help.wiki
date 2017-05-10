# 讯推常见问题解答 #  
### 1. 文档以及推送示例 ###  
推送文档记录在如下网页，集成方式以及错误描述都记录其内：

	http://www.xfyun.cn/static/xpush/restapi.html

推送**python**示例如下：

	https://github.com/xfyun/xpushRestAPI/blob/master/PushPythonSample.py

### 2. 错误*13102* ###  
出现该错误码是因为用户在计算签名存在错误，请用户仔细对比一下步骤。

1. 提取请求方法method（GET或POST）；
2. 提取请求url信息，包括Host字段的IP或域名和URI的path部分，注意不包括Host的端口和Path的querystring。请在请求中带上Host字段，否则将视为无效请求。
3. 将请求参数（不包括sign参数）格式化成K=V方式，注意：计算sign时所有参数不应进行**urlencode**；
4. 将格式化后的参数以K的字典序升序排列，拼接在一起，注意字典序中大写字母在前
5. 拼接请求方法、url、排序后格式化的字符串以及应用的api_key；
6. 将5形成字符串计算MD5值，形成一个32位的十六进制（字母小写）字符串，即为本次请求sign（签名）的值；Sign=MD5($http_method$url$k1=$v1$k2=$v2$api_key); 该签名值基本可以保证请求是合法者发送且参数没有被修改，但无法保证不被偷窥。
	
		示例：		
		POST请求到接口http://xpush.voicecloud.cn/rest/3.0/push.do，有5个参数，appid=123、did=10000002 、push_type=0、
		msg_type=0、message={"title": "hello", "content": "world"}、api_key为aaabbbcccdddeeefff。
		
		1. POST
		2. http://xpush.voicecloud.cn/rest/3.0/push.do
		3. appid=123、did=10000002 、push_type=0、msg_type=0、message={"title": "hello", "content": "world"}
		4. appid=123did=10000002message={"title": "hello", "content": "world"}msg_type=0push_type=0
		5. POSTxpush.voicecloud.cn/rest/3.0/push.doappid=123did=10000002
			message={"title": "hello", "content": "world"}msg_type=0push_type=0aaabbbcccdddeeefff
		6. sign=MD5(第五步中拼接的字符串)，假设得到的值为:abcdefg123456。

		最终body内容为:
		appid=123&did=10000002&push_type=0&essage={"title": "hello", "content": "world"}&msg_type=0&sign=abcdefg123456，

**注意：**  
在计算sign时，K=V中的V不需要进行**urlencode**，但是在最终请求时需要对V进行urlencode，避免中文或者标点在协议中产生的歧义。
	
### 3. 错误*13109* ###  

	本请求的unix时间戳，用于确认请求的有效期。默认情况下，请求时间戳与服务器时间（北京时间）偏差大于600秒则会被拒绝

### 4. 设备在线查询 ###  
讯推支持的设备类型为android和ios，对于ios的推送来说是由讯推服务端将消息推送到apns服务器上，其设备在线状态不可查。对于android设备在线状态信息，我们提供了查询在线状态的rest接口，详见文档<<状态查询API1.0.0>>。用户可以在推送前后查询该设备是否在线用来适配自己的业务或者纠错：

	http://xpush.voicecloud.cn/rest/2.0/status/query_dvc_status?appid=123&did=100000002&sign=abcdefg123456
	其中appid和did为用户需要查询的did在线信息，sign计算方法请见#2.错误13102#中的计算方法

	返回：
	{"100000002":"online", "ret": 0}

### 5. 推送状态查询 ###  
讯推提供接口可以查询消息的推送情况，详见文档<<状态查询API1.0.0>>。用户可以在推送后查询推送消息是否成功：

	http://xpush.voicecloud.cn/rest/2.0/status/query_msg_status?appid=123&mid=d5454654&sign=abcdefg123456
	其中appid和did为用户需要查询的did在线信息，mid为用户调用接口返回的sid，sign计算方法请见#2.错误13102#中的计算方法

	返回：
	{"mms-success": "100", "mms-fail": "0", "rs-online": 100, "rs-offline": "0", "es-offline": "0", "ret": 0}
	其中：
	rs-online: 设备在线数
	rs-offline: 设备离线数
	mms-success: 推送消息总数
	mms-fail: 推送消息失败数
	es-offline: 未到达设备数

	对于单推来说rs-offline不为0或者es-offline不为0表示推送失败
	对于多推或群推来说mms-fail + rs-offline + es-offline数为失败总数

### 6. android设备收不到推送 ###  
在使用push.do接口返回**ret**字段为0或者在推送页面推送后显示推送成功时，表示讯推服务端收到请求，具体可以使用**#5. 推送状态查询#**接口来查询推送情况，或者在开放平台页面上的**推送详情-->实时数据**来查看具体下发情况。如果存在目标设备未收到推送则可能的原因及解决办法主要是：

		1. 目标设备的did错误。  
			尝试方法：安装官方推送demo查看did是否正确。

		2. 目标设备网络状况差或未联网。
			尝试方法：使用设备在线接口查询设备是否在线。

		3. 推送消息在手机端被相关优化软件拦截。
			尝试方法：查看相关手机端优化软件。
		
		4. 手机端app推送被禁用。
			尝试方法：打开app的推送权限。

		5. 推送目标设备讯推sdk所在的service进程被系统杀死（尤其在android6.0以上系统中）。
			尝试方法：在用户app切换到后台运行或用进程管理软件杀死进程后调用设备在线接口查询是否在线，若不在线暂无方法解决。

除以上生产环境中出现的问题外，用户还可以在集成时：
	
		1. 安装官方推送demo进行测试。
		2. 通过推送透传消息进行测试，查看消息能否到达app。

### 7. ios设备收不到推送 ###  
在使用push.do接口返回**ret**字段为0或者在推送页面推送后显示推送成功时，表示讯推服务端收到请求。如果存在目标设备未收到推送则可能的原因及解决办法主要是：

		1. deviceToken错误。
			尝试方法：确认deviceToken是否及时更新，如果确定则寻找讯推支持人员进行支持。		

		2. 证书错误。
			尝试方法：确认上传给讯推的证书是最新的证书，如果确定则寻找讯推支持人员进行支持。		

		3. 目标设备网络状况差或未联网。
			尝试方法：由用户自行查看目标设备网络状况。

		4. 推送消息在手机端被相关优化软件拦截。
			尝试方法：查看相关手机端优化软件。
		
		5. 手机端app推送被禁用。
			尝试方法：打开app的推送权限。

		6. 消息已推送到apns，但是apns不保证一定推送到目标设备上。
