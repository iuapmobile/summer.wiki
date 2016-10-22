## summer.callAction()
访问MA服务器，调用MA上指定Controller类的指定方法
### 语法
    summer.callAction({
       "viewid" : "xxx.xxx.xx",//后台带包名的Controller名
       "action" : "methodName",//方法名,
       "params" : {a:1,b:2},//自定义参数
       "autoDataBinding" : true,//请求完毕后，是否进行数据绑定，如果没有该属性，则默认不绑定。
       "contextmapping" : "fieldPath",//将返回结果映射到指定的Context字段上，如果没有该属性，则默认为替换整个Context
       "callback" : "mycallback()",//请求回来后执行的js方法
       "error" : "myerror()"//失败回调的js方法
    })
### 参数：
+ **viewid**：后台带包名的Controller名，即在src/public包下建立的类
+ **action**：上述类中的方法名
+ **params**：自定义参数，json格式
+ **autoDataBinding**: 请求结束后，是否进行数据绑定，如果无该属性，则默认不绑定
+ **contextmapping**：context中字段的全路径，如果没有指定该属性，则默认为替换整个Context。
                      取值可以为常量"none"，表示若有返回数据也将不做任何操作，即不会影响Context
                      取值可以是带全路径的字段名，例如a，a.b, a.b.c, 
                      取值可以是{a:x,b:y}，表示返回数据中的x替换Context中的a字段，返回数据中的y替换Context中的b字段
+ **callback**：请求成功后执行的js方法
+ **error**：请求失败后执行的js方法

### 示例代码：
        function cbcallma() {
                       var result = $ctx.getJSONObject().result;
                       $summer.alert(result);
        }
        function errorcallma() {
                       $summer.alert("error!");
        }
        summer.callAction({
                       "viewid" : "a.b.data", //后台带包名的Controller名
                       "action" : "getData", //方法名,
                       "mydata" : "{a:123,b:465}", //自定义参数
                       "callback" : "cbcallma()", //请求回来后执行的ActionID
                       "error" : "errorcallma()"//失败回调的ActionId
        });
### [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qService)   