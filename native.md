## summer框架调用原生服务的方法
### 标准模式
新编写的summer框架中定义了一级api用于调用原生服务。在html页面中引入summer.js.   
####  使用打开相机服务的示例代码：
      function test33(){
          summer.openCamera({
            callback : function(sender, args){
            alert(typeof args); //object
            alert(typeof(args.imgPath)); //string
            alert(args.imgPath);
            $('.pic').attr('src',args.imgPath);
            }
         });
      }
####  调用生成二维码服务的示例代码：
    function openTwocode(){
      var twocodepath=summer.generateQRCode({
           size : 30,//二维码正方形的宽高
           content : "你好！"//生成二维码所需的源文字 string类型
       });
       var qq = twocodepath;		//string 图片路径
       $('.pic').attr('src',qq);
   }
####

