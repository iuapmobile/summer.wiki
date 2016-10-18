##summer.UMService与服务器服务处理
### summer.UMService.get ()
    以get方式向服务器索求数据的请求
##### 代码演示
    summer.UMService.get({
       "url" : "http://opentest.yonyoutelecom.cn/mobile/isvName.do?account=qinfx&q=",//必选参数，get请求的URL
       "callback" : function (sender,args){
             //返回结果类型为对象，键值为resule的结果类型为json数组格式的字符串类型。
             var str=args.result;
             var arr=(eval(args.result)[1];
             var obj=eval(args.result)[1].text;
        }/*,
       "header":{
            "Content-Type":"application/x-www-form-urlencoded",//可选参数，方便开发者设置请求的header
            "User-Agent":"imgfornote"
        },
        "timeout" : "5"*//可选参数，超时时间，单位为秒
    })
### summer.UMService.post ()
    以post方式向服务器索求数据的请求
##### 代码演示
    summer.UMService.post({
       "url" : "http://opentest.yonyoutelecom.cn/mobile/isvName.do?account=qinfx&q=",//必选参数，post请求的URL
       "callback" : function (sender,args){
             //返回结果类型为对象，键值为resule的结果类型为json数组格式的字符串类型。
             var str=args.result;
             var arr=(eval(args.result)[1];
             var obj=eval(args.result)[1].text;
        }/*,
        "data" : {a:1,b:2},//可选参数，post请求的要写入的条件数据，须为json对象
       "header":{
            "Content-Type":"application/x-www-form-urlencoded",//可选参数，方便开发者设置请求的header
            "User-Agent":"imgfornote"
        },
        "timeout" : "5"*//可选参数，超时时间，单位为秒
    })
### summer.UMService.callAction()
    访问MA服务器，调用MA上指定Controller类的指定方法
##### 代码演示：
         summer.UMService.callAction({
             "viewid" : "xxx.xxx.xx",//后台带包名的Controller名
             "action" : "methodName",//方法名,
             "params" : {a:1,b:2},//自定义参数
             "autoDataBinding" : true,//请求完毕后，是否进行数据绑定，如果没有该属性，则默认不绑定。
             "contextmapping" : "fieldPath",//将返回结果映射到指定的Context字段上，如果没有该属性，则默认为替换整个Context
             "callback" : function (args) {
                 $summer.alert(args);
             },//请求回来后执行的js方法
             "error" : "myerror()"//失败回调的js方法
         })

## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qService)