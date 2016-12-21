应用内升级app

### 语法
    summer.upgrade(json, successFn, errorFn);
##### 例如
    summer.upgrade({
        url:"",
        version:{
        versionCode:'',
        versionName:'',
        },
        showProgress:false
    },function(res){

    },function(err){

    })

### 参数
json是该方法所需要的参数
successFn是成功回调
errorFn是失败回调

其中json参数的内部字段含义如下
#### url：
类型：string
要更新的app文件所在的服务器端地址
#### version
类型：json
传给后台版本信息，为要更新的版本号和版本名称
#### showProgress
类型：boolean
是否显示默认加载进度，true为显示，false不显示，默认为false
#### successFn
##### 返回值是一个json，其格式如下：
    {
        isfinish:false,//是否下载完成，true表示已经下载完成，false表示正在下载；
        percent："30"//已下载的百分比
        fileSize："12986801" //已下载文件的大小，单位btye。
    }
#### errorFn
    {
        msg:"服务器地址链接超时",//下载失败的原因
    }

### 示例代码
     summer.upgrade({
                    "url":"http://123.103.9.205:8090/mwap/"+jsonVersionInfoOfServer.download,
                     showProgress:true,
                      "version":{
                            versionCode:jsonVersionInfoOfServer.versionCode,
                            versionName:jsonVersionInfoOfServer.versionName
                             }
                      }, function(res){
                             if(res.isfinish == true){
                                summer.openWin({ //下载完成后重新打开页面，为已更新的新版本
                                   url:'index.html',
                                   isKeep:false
                                 });
                             }
                         },function(){
                             alert("app升级error");
                         })
### 补充说明

该方法支持
iOS系统，Android系统
