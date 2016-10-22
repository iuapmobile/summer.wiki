## summer.post()
以post的方式向后台提交数据
### 语法：
    summer.post(url,param, header, successFn, errFn);
 + **url** :String 请求的url地址;
 + **param** :Json 传递的参数;
 + **header** :Json 请求声明头
 + **successFn** :Json 成功的回调函数。成功的回调函数包括三部分：status 响应状态200;data 返回的数据,
                  字符串格式,需要转换成json;headers 成功返回的响应头 Json。
 + **errFn** :Json  失败的回调函数。失败的回调函数包括三部分：status 响应状态;error 服务器返回的错误信息,字符串格式;
               headers 成功返回的响应头 Json。


### 示例代码：
        cordovaHTTP.post("https://google.com/",
                   {id: 12,message: "test"},
                   { Authorization: "OAuth2: token" },
                   function(response) {
                     alert(response.status);
                     alert($summer.strToJson(response.data);
                   },
                   function(response) {
                      alert(response.error);
                   }
                   );   
### [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qService)
