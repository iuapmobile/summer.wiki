### 获取当前APP的版本信息
### 返回值
返回值是一个json对象，其结构是   
     
    {    
        versionCode:"3"    
        versionName:"1.0.3"    
    }    
### 语法
    summer.getAppVersion()

### 示例代码
    var versionInfo = summer.getAppVersion();
    versionInfo.versionCode
    versionInfo.versionName