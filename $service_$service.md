##$service与服务器服务处理
### $service.get ()
    向服务器索求数据的请求
##### 示例代码
    $service.get({
       "url" : "www.xxx.comxxxxxx.html",
       "callback" : function (sender,arges){	
                  alert(eval(arges.result));
        }/*, 
       "header":{
            "Content-Type":"application/x-www-form-urlencoded",
             "User-Agent":"imgfornote"
        },
        "timeout" : "5"*/
    })