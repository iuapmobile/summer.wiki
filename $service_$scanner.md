##$scanner是提供二维码扫描的服务对象
### $scanner.open ()
   打开二维码扫描
##### 代码演示
    $scanner.open({
        callback : function (arges){        
             $('.pic').attr('src',JSON.parse(args.result).imgPath)
             //返回的args是个json对象，arges的result键值是个string类型，需要转换成json对象，转换完成后里面的imgPath键值是照片的路径
        }
    })	 

### $scanner.generateQRCode()
   把字符串生成二维码 
##### 代码演示
    var twocodepath=$scanner.generateQRCode({
        size : 30,//二维码正方形的宽高
        content : "text"//生成二维码所需的源文字
    });	
    //返回类型string,是图片路径
    $('.pic').attr('src',twocodepath)

## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/q%24scanner)