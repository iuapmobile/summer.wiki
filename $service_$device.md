### $device.getTimeZoneID
    获取时区ID（支持Android）
##### 示例代码
    alert($device.getTimeZoneID())

### $device.getTimeZoneDisplayName ()
    获取时区DisplayName（支持Android）
##### 示例代码
    alert($device.getTimeZoneDisplayName())

### $device.getLocation ()
   获取位置信息(支持ios)
##### 示例代码
    $device.getLocation({
	     "bindfield" : "location", //位置信息回写的绑定字段
	     "callback" :  function(args){$alert(args)},  //回调执行的JS方法				
	     "single" : "true", //是否只获取1次
	     "isgetaddress" : "true", //是否需要获取地址
	     "network" : "true" //是否使用wifi定位
    })	

### $device.openWebView ()
   打开网页（支持Android）
##### 示例代码
    $device.openWebView({
        "url" : "http://www.yyuap.com"
    });

### $device.getInternalMemoryInfo()
    获取内部存储信息
##### 示例代码
    alert($device.getInternalMemoryInfo())

### $device.getExternalStorageInfo ()
    获取外部存储信息，该服务只针对Android
##### 示例代码
    alert($device.getExternalStorageInfo())

### $device.getMemoryInfo ()
    获取存储信息
##### 示例代码
    alert($device.getMemoryInfo())

### $device.getDeviceInfo ()
    获取设备信息
##### 示例代码
    alert($device.getDeviceInfo ())

## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/q%24scanner)



