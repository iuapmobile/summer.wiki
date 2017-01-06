## summer.callService()
提供扩展原生服务的方法

### 语法
    summer.callService(
		serviceType,
		jsonArgs,
		isSync
	)
	
### 参数：
+ **serviceType**：原生方法名
+ **jsonArgs**：自定义参数，json格式，无参调用统一使用{}
+ **isSync**: 异步（true 同步）

### 示例代码：
	summer.callService(
		"UMDevice.openCamera",//原生方法名字（类名+方法名）
		args,//参数
		false//异步（true 同步）
	)

