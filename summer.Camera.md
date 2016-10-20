##summer.UMCamera是对相机、图库等操作的服务对象
### summer.openCamera ()
    该方法用来打开系统相机，支持回调callback。通常获取相机拍摄的照片通过callback来实现。
##### 代码演示
    summer.openCamera({
        callback : function(args){
               $('.pic').attr('src',args.imgPath)
               //返回的args是个json对象，key值为imgPath是照片的路径类型为string
	    }
    })   

### summer.openPhotoAlbum()
    该方法用来打开系统相册
##### 代码演示
    summer.openPhotoAlbum({
            callback : function (arges){
             $('.pic').attr('src',args.imgPath)
             //返回的args是个json对象，key值为imgPath是照片的路径类型为string
            }
    })
## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qCamera)