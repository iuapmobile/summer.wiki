## summer.screenShot()
##### 手机截屏服务
### 语法：
   summer.screenShot(params);
+ **params**:传递的一个json数据，内部callback为成功的回调函数，保存截屏图片的本地存储地址；


### 示例代码：
      summer.screenShot({
        callback : function(args) {
            $summer.alert(args);
        }
      });
### [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qDevice)