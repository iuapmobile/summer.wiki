### Xservice的封装API
var plug = summer.require('summer-plugin-service.XService');
plug.call(srvName,$summer.strToJson(strJson));


summer


#summer.callCordova，异步调用
this.cordova.require(xxxPlugName).xxxPlugMethod(json, successFn, errFn)


#summerBridge对象，同步调用
summerBridge.callSync(srvName,strJson);

summerBridge.callSync("UMDevice.getSysInfo",strJson);