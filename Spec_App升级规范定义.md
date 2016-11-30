app升级分为2大类：    
app升级与app内升级    
## 一、app升级
即整个app进行升级，平台共提供2个方法    
方法1：当前app版本获取----geApptVersion()    
方法2：app升级-----------upgradeApp()
    
### 1、getAppVersion()----app版本获取
    js端通过summerBridge进行**同步调用**，调用方式如下：  
      
            var ret = summerBridge.callSync('XUpgrade.getAppVersion',{});   
             
    返回值为一个json，其中包含    
    
        {
            versionCode : "3",
            versionName : "1.0.3"
        }  
      
    可以通过键值访问：        
    json.versionCode    
    json.versionName    

### 2、upgradeApp()-----app升级
    js端通过cordova桥异步调用，调用方式如下：    
    
    cordova.require('summer-plugin-core.XUpgrade').upgradeApp(json, successFn, errFn);
    
### [参数及用法参见](https://github.com/iuapmobile/summer/wiki/summer.upgradeApp)

## 二、app内升级
### 1、版本获取-----getVersion()

js端通过summerBrid桥来获取当前app的内部升级包到版本信息，默认第一次安装后获取的版本信息等同于整个ap的版本信息    
也就是说，app首次安装后getVersion()和getAppVersion()取的都是工程代码里配置文件里的versionCode和versionName
调用方式如下：        
        
平台内部调用  var ver ＝ summerBridge.callSync('XUpgrade.getVersion',{});   
对外API调用 　var ver = vsummer.getVersion()//得到但结果为json，例如{versionCode:'3', versionName:'1.0.3'}    
    
### 2、app内升级-----upgrade()
应用内升级，即仅仅升级www部分    

    return cordova.require('summer-plugin-core.XUpgrade').upgrade(json, successFn, errFn);    
    


## 三、应用升级方案
应用升级支持将APP和plist文件上传至第三方应用商店。    
涉及的3个方法：    
（1）检查服务器端APP最新版本信息      
（2）获取当前App版本信息    
（3）比较二者版本信息后，调用升级方法进行升级    
    
其中（1），服务器端的最新版本信息的获取，由服务器端提供，手机端以http请求的方式请求获取。    
    
#### 实现一个完整的APP升级方案步骤如下：    
第一步 检查服务器端版本信息    
    http请求指定好的url，返回版本信息，从而获取最新的版本信息，通常返回的是一个JSON对象对应的字符串，格式如下        
    {    
        versionCode:5    
        versionName:"1.2.3"       
    }        
  
第二步 获取当前App版本信息    
    调用summer.getAppVersion().versionCode    
第三步 比较二者版本信息，进行升级  
    当前版本号来和第一步中的lastestVersionCode进行比较，满足条件后，调用summer.upgradeApp()进行升级            

## 四、应用内升级方案