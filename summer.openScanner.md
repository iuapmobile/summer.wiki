## summer.openScanner()
##### 打开二维码扫描
### 语法：
    summer.openScanner(params);
#### params
+ **callback**:扫描二维码成功后返回的函数，返回的数据中含有扫描的内容；

### 示例代码
      summer.openScanner({
        callback : function (args){
            $summer.alert(args)
        }
     });
### [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qScanner)
