安装应用，如果是苹果的AppStore应用地址，将会跳转到AppStore应用详情页面


### 语法
    
    summer.installApp({params})
    
### params
#### appUri：
* 类型：字符串
* 默认值：无
* 描述：目标应用的资源文件标识。Android上为apk包的本地路径，如file://xxx.apk；iOS上为应用安装包对应的plist文件地址



### 示例代码
    
    //Android用法：
    summer.installApp({
        appUri: 'file://xx/xxx.apk'
    });
    
    //iOS用法：
    summer.installApp({
        appUri: 'https://list.yonyouapp.com/list/iuapAppZv7.1.plist' //安装包对应plist地址
    });
    
### 可用性
iOS系统，Android系统   
可提供的1.0.0及更高版本