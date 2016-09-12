##$scanner是提供二维码扫描的服务对象
### $scanner.open ()
   打开二维码扫描
##### 示例代码
    $scanner.open({
        callback : function (arges){        
            alert("二维码扫描结果:" + arges);
        }
    })	 

### $scanner.generateQRCode()
   把字符串生成二维码 
##### 示例代码
    var twocodepath=$scanner.generateQRCode({
        size : 30,//二维码正方形的宽高
        content : "text"//生成二维码所需的源文字
    });		
    alert(twocodepath)

## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/q%24scanner)