##$service与服务器服务处理
### $service.get ()
    以get方式向服务器索求数据的请求
##### 示例代码
    $service.get({
       "url" : "www.xxx.comxxxxxx.html",//必选参数，get请求的URL
       "callback" : function (sender,arges){	
             alert(typeof arges);//返回结果类型为对象
        }/*, 
       "header":{ 
            "Content-Type":"application/x-www-form-urlencoded",//可选参数，方便开发者设置请求的header
            "User-Agent":"imgfornote"
        },
        "timeout" : "5"*//可选参数，超时时间，单位为秒
    })
### $service.post ()
    以post方式向服务器索求数据的请求
##### 示例代码
    $service.post({
       "url" : "www.xxx.comxxxxxx.html",//必选参数，post请求的URL
       "callback" : function (sender,arges){	
             alert(typeof arges);//返回结果类型为对象
        }/*, 
       "header":{
            "Content-Type":"application/x-www-form-urlencoded",//可选参数，方便开发者设置请求的header
            "User-Agent":"imgfornote"
        },
        "timeout" : "5"*//可选参数，超时时间，单位为秒
    })

## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/q%24service(post%20get))