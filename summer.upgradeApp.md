升级app

### 语法
    summer.upgradeApp(json, successFn, errorFn);    
    例如    
    summer.upgradeApp({
        url:""
    },function(){
    
    },function(){
    
    })

### 参数 
json是该方法所需要的参数，核心参数为url    
successFn是成功回调    
errorFn是失败回调    

其中json参数的内部字段含义如下     
#### url：
类型：字符串  
默认值：无  
描述：页面地址，可以为本地文件路径，支持相对路径和绝对路径，也可以为远程地址即http(s)互联网网址路径
### 示例代码  
    summer.upgrade({
        id: 'page1',
        url: 'html/page1.html',
        pageParam: {
            name: 'test'
        }
    });

### 补充说明  

该方法支持    
iOS系统，Android系统  
 