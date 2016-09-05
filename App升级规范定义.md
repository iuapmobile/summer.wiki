分为app升级与app内升级
## app升级
提供两个方法    
方法1：当前app版本获取    
方法2：app升级    
    
### app版本获取
js端通过cordova桥进行整个app的升级，调用方式如下：    
 return cordova.require('summer-plugin-core.XUpgrade').getAppVersion(json, successFn, errFn);    

### app升级
js端通过cordova桥进行整个app的升级，调用方式如下：    
 return cordova.require('summer-plugin-core.XUpgrade').upgradeApp(json, successFn, errFn);

### [参数及用法参见](https://github.com/iuapmobile/summer/wiki/summer.upgradeApp)

## app内升级
### app版本获取
js端通过cordova桥进行整个app的升级，调用方式如下：    
 return cordova.require('summer-plugin-core.XUpgrade').getVersion(json, successFn, errFn); 
### app内升级
仅仅升级www部分
 return cordova.require('summer-plugin-core.XUpgrade').upgrade(json, successFn, errFn);


## 升级方案
### 第一步 检查服务器端版本信息
### 第二步 获取当前App版本信息
### 第三步 比较二者版本信息，进行升级