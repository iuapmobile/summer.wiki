分为app升级与app内升级
## 一、app升级
提供两个方法    
方法1：当前app版本获取----geApptVersion()    
方法2：app升级-----------upgradeApp()
    
### 方法1、getAppVersion()----app版本获取
js端通过cordova桥调用，调用方式如下：    
    var ret = summerBridge.callSync('XUpgrade.getAppVersion',{});    
返回值为一个json，其中包含
    {
        versionCode : "3",
        versionName : "1.0.3"
    }    
可以通过键值访问：        
json.versionCode    
json.versionName    

### 方法2、upgradeApp()-----app升级
js端通过cordova桥调用，调用方式如下：    
    cordova.require('summer-plugin-core.XUpgrade').upgradeApp(json, successFn, errFn);

### [参数及用法参见](https://github.com/iuapmobile/summer/wiki/summer.upgradeApp)

## 二、app内升级
### 1、版本获取-----getVersion()
js端通过cordova桥进行整个app的升级，调用方式如下：    
 return cordova.require('summer-plugin-core.XUpgrade').getVersion(json, successFn, errFn); 
### 2、app内升级-----upgrade()
应用内升级，即仅仅升级www部分
 return cordova.require('summer-plugin-core.XUpgrade').upgrade(json, successFn, errFn);


## 三、应用升级方案
第一步 检查服务器端版本信息
第二步 获取当前App版本信息
第三步 比较二者版本信息，进行升级

## 四、应用内升级方案