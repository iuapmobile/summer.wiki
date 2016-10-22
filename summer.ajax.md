## summer.ajax()
通过http请求远程数据
### 语法：
    summer.ajax(json, successFn, errFn);
 + **json** :Json  请求传递的内容;type 请求的方式'get'或者'post';param 请求传递的参数；header 请求声明头；
 + **successFn** :Json 成功的回调函数。成功的回调函数包括三部分：status 响应状态200;data 返回的数据,
                  字符串格式,需要转换成json;headers 成功返回的响应头 Json。
 + **errFn** :Json  失败的回调函数。失败的回调函数包括三部分：status 响应状态;error 服务器返回的错误信息,字符串格式;
               headers 成功返回的响应头 Json。


### 示例代码：
        cordovaHTTP.ajax({
                   type:"https://google.com/",
                   param:{id: 12,message: "test"},
                   header:{ Authorization: "OAuth2: token" }
                   },
                   function(response) {
                     alert(response.status);
                     alert($summer.strToJson(response.data);
                   },
                   function(response) {
                      alert(response.error);
                   }
                   );
### [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qService)
