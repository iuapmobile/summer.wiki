##$scanner是提供二维码扫描的服务对象
### $scanner.open ()
   打开二维码扫描
##### 示例代码
    $scanner.open({
        callback : function (arges){        
            alert("二维码扫描结果:" + arges);
        }
    })	 
## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/q%24scanner)