## summer.openCamera()
##### 该方法用来打开系统相机，支持回调callback。通常获取相机拍摄的照片通过callback来实现。
### 语法：
   summer.openCamera(params)；
#### params；
   + **callback**:拍照成功的回调函数，保存照片本地的存储地址；



### 示例代码：
     summer.openCamera({
          callback : function(args){
            $summer.alert(args);
            alert(args.imgPath);
          }
      });

### [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qCamera)
