## summer.capturePhoto()
##### 获取手机相册图片
### 语法：
    summer.capturePhoto(params);
+ **params** : 传递的一个json对象，内部为成功的回调函数；



### 示例代码：
    summer.capturePhoto({
        callback : function(args) {
            $summer.alert(args)
        }
    }); 
### [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qDevice)