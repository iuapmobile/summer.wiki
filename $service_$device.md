### $device.getTimeZoneID
    获取时区的ID（支持Android）返回结果为 08:00
##### 代码演示
    alert($device.getTimeZoneID())

### $device.getTimeZoneDisplayName ()
    获取时区的DisplayName（支持Android）返回结果为 Asia/Shanghai
##### 代码演示
    alert($device.getTimeZoneDisplayName())

### $device.getLocation ()
   获取位置信息(支持ios) 返回结果为json对象 键值为location是个string类型，需要转换成json对象，对象中的longitude为经度，latitude为纬度
##### 代码演示
    $device.getLocation({
	     "bindfield" : "location", //位置信息回写的绑定字段
	     "callback" :  function(args){
                              alert('经度为'+JSON.parse(args.location).longitude);
                              alert('纬度为'+JSON.parse(args.location).latitude);
                           },  //回调执行的JS方法				
	     "single" : "true", //是否只获取1次
	     "isgetaddress" : "true", //是否需要获取地址
	     "network" : "true" //是否使用wifi定位
    })	

### $device.openWebView ()
   打开网页（支持Android）
##### 代码演示
    $device.openWebView({
        "url" : "http://www.yyuap.com"
    });

### $device.getInternalMemoryInfo()
    获取内部存储信息
##### 代码演示
    alert($device.getInternalMemoryInfo())

### $device.getExternalStorageInfo ()
    获取外部存储信息，该服务只针对Android
##### 代码演示
    alert($device.getExternalStorageInfo())

### $device.getMemoryInfo ()
    获取存储信息
##### 代码演示
    alert($device.getMemoryInfo())

### $device.getDeviceInfo ()
    获取设备信息
##### 代码演示
    alert($device.getDeviceInfo ())

## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/q%24scanner)



