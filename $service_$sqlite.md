##$sqlite是数据库服务对象，可以进行数据库增、删、改、查等操作
### $camera.open ()
    该方法用来打开系统相机，支持回调callback。通常获取相机拍摄的照片通过callback来实现。
##### 代码演示
    $camera.open({
        callback : function(args){
               $('.pic').attr('src',JSON.parse(args.result).imgPath)
               //返回的args是个json对象，arges的result键值是个string类型，需要转换成json对象，转换完成后里面的imgPath键值是照片的路径
	    }
    })   

### $camera.openPhotoAlbum()
    该方法用来打开系统相册
##### 代码演示
    $camera.openPhotoAlbum({
            callback : function (arges){
             $('.pic').attr('src',JSON.parse(args.result).imgPath)
             //返回的args是个json对象，arges的result键值是个string类型，需要转换成json对象，转换完成后里面的imgPath键值是照片的路径
            }
    })
## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/q%24camera)