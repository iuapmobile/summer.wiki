# [summerBridge](https://github.com/iuapmobiduixingle/summer/wiki/trainingVideo)
,
##     summerBridge.callSync(serviceName, args)
### 同步桥对象定义及调用：
    summerBridge.callSync(serviceName, args)   

其中：   
	summerBridge为native声明js对象   
	callSync为native执行服务的方法，所有同步服务都通过callSync调用

### 参数说明：   
	serviceName，字符类型，格式固定为"xxxClass.xxxMethod",其中xxxClass表示一个原生类，
						xxxMethod表示该类的一个方法，例如"UMDevice.openCamera"
	args，字符类型，JSON的字符串形式，表示该服务所需的参数，

#### 示例代码
     summerBridge.callSync("UMFile.readFile",JSON.stringify({"path":"myfile0"}))
