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
    summer.upgradeApp({
        url:"http://pkg3.fir.im/1b61a5dffe0c634371036f81e353f214453bc838.apk?attname=loan_mobile.apk_1.apk"
    },function(ret){
     ret.state
ret.savePath
         if (ret && 0 == ret.state) {/* 下载进度 */
             summer.toast({
             msg : "正在下载应用" + ret.percent + "%",
                                                duration : 2000
             });
                                        }
                                        if (ret && 1 == ret.state) {/* 下载完成 */
                                            var savePath = ret.savePath;
                                            api.installApp({
                                                appUri : savePath
                                            });
                                        }
    },function(ret){
    
    })
#### successFn
返回值是一个json，其格式如下：    
    {
        state:"1",//下载的状态取值范围0 | 1，  0表示未下载完  1表示下载完成
        savePath：''//下载app后的保存路径
    }
#### errorFn
    {
        msg:"服务器地址链接超时",//下载失败的原因
    }
### 补充说明  

该方法支持    
iOS系统，Android系统  
 