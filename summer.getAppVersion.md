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
    alert(typeof versionInfo.versionCode == "string")//结果：true
    alert(typof versionInfo.versionName == "string")//结果：true
    alert(versionInfo.versionCode)//结果："3"
    alert(versionInfo.versionName)//结果："1.0.3"
    verion