## app升级
### app升级
js端通过cordova桥进行整个app的升级，调用方式如下：    
 return cordova.require('summer-plugin-core.XUpgrade').upgradeApp(json, successFn, errFn);

### [参数及用法参见](https://github.com/iuapmobile/summer/wiki/summer.upgradeApp)