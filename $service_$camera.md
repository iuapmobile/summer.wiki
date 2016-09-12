##$camera是对相机、图库等操作的服务对象
### $camera.open ()
    该方法用来打开系统相机，支持回调callback。通常获取相机拍摄的照片通过callback来实现。
##### 示例代码
    $camera.open({
        callback : function(args){
	       alert(args);
	    }
    })   

### $camera.openPhotoAlbum()
    该方法用来打开系统相册
##### 示例代码
    $camera.openPhotoAlbum({
            callback : function (arges){
              alert(arges)  
            }
    })
## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/q%24camera)