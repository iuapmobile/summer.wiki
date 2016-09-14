### $device.getTimeZoneID
    获取时区的ID（支持Android）,返回结果为 08:00
##### 代码演示
    var str =$device.getTimeZoneID()

### $device.getTimeZoneDisplayName ()
    获取时区的DisplayName,（支持Android）返回结果为 Asia/Shanghai
##### 代码演示
    var str =$device.getTimeZoneDisplayName()

### $device.getLocation ()
   获取位置信息(支持ios) ,返回结果为json对象 键值为location是个string类型，需要转换成json对象，对象中的longitude为经度，latitude为纬度
##### 代码演示
    $device.getLocation({
	     "bindfield" : "location", //位置信息回写的绑定字段
	     "callback" :  function(args){
                              var str1 ='经度为'+JSON.parse(args.location).longitude;
                              var str2 ='纬度为'+JSON.parse(args.location).latitude;
                           },  //回调执行的JS方法				
	     "single" : "true", //是否只获取1次
	     "isgetaddress" : "true", //是否需要获取地址
	     "network" : "true" //是否使用wifi定位
    })	

### $device.openWebView ()
   打开网页（支持Android）,通过改变url地址跳转新的网页
##### 代码演示
    $device.openWebView({
        "url" : "http://www.yyuap.com"
    });

### $device.getInternalMemoryInfo()
    获取内部存储信息 ,返回结果为json对象第一个键值为总的存储空间，第二个键值为空余存储空间
##### 代码演示
    var json =$device.getInternalMemoryInfo()

### $device.getExternalStorageInfo ()
    获取外部存储信息，该服务只针对Android,返回结果为json对象第一个键值为总的存储空间，第二个键值为空余存储空间
##### 代码演示
    var json =$device.getExternalStorageInfo()

### $device.getMemoryInfo ()
    获取存储信息,该服务只针对Android,返回结果为json对象第一个键值为总的存储空间，第二个键值为空余存储空间，其它键值为个文件所占内存
##### 代码演示
    var json =$device.getMemoryInfo()

### $device.getDeviceInfo ()
    获取设备信息，返回结果为json对象，只要键值有'screen'设备的尺寸；'os'设备系统名称
##### 代码演示
    var json =$device.getDeviceInfo ()

## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/q%24device)



