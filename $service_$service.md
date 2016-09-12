##$service与服务器服务处理
### $service.get ()
    向服务器索求数据的请求
##### 示例代码
    $service.get({
       "url" : "www.xxx.comxxxxxx.html",
       "callback" : function (sender,arges){	
             alert(typeof arges);//返回结果类型为对象
        }/*, 
       "header":{
            "Content-Type":"application/x-www-form-urlencoded",
            "User-Agent":"imgfornote"
        },
        "timeout" : "5"*/
    })