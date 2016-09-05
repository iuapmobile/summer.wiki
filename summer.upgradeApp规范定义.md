## app升级
### app升级
js端通过cordova桥进行整个app的升级，调用方式如下：    
 return cordova.require('summer-plugin-core.XUpgrade').upgradeApp(json, successFn, errFn);

#### json参数
#### url
下载新版本的地址

### 示例代码
    summer.upgradeApp(json, successFn, errorFn);    
    例如    
    summer.upgradeApp({
        url:""
    },function(){
    
    },function(){
    
    })



## app内升级