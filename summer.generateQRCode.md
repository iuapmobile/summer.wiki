## summer.generateQRCode()
#####  把字符串生成二维码 
### 语法：
    summer.generateQRCode(size,content);
+ **size**:Number 二维码正方形的宽高；
+ **content**：String 需要生成二维码的内容



### 示例代码：
     var twocodepath=summer.generateQRCode({
        size : 30,//二维码正方形的宽高
        content : "text"//生成二维码所需的源文字 string类型
      });
      $summer.alert(twocodepath)
### [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qScanner)
