## summer.openPhotoAlbum()
##### 打开系统相册
### summer.openPhotoAlbum(params);
#### params
+ **callback**:选取照片成功后成功的回调，保存照片本地的存储地址；

### 示例代码
    summer.openPhotoAlbum({
        callback : function (args){
           $summer.alert(args);
            alert(args.imgPath);
            
        }
    });  
### [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qCamera)
