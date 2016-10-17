##summer.UMNet是获取当前设备网络信息的服务对象
### summer.UMNet.available()该方法用来获取网络是否可用的状态，返回值为为boolean类型   true||false
##### 示例代码
    var net=summer.UMNet.available()  
### summer.UMNet. getNetworkInfo ()该方法用来获取当前网络信息，返回当前设备网络信息，返回值为json类型{"Type":"WiFi"}
##### 示例代码
   var net =summer.UMNet. getNetworkInfo ()

## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qNet)