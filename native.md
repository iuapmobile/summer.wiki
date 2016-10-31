## summer框架调用原生服务的方法
### 标准模式(**推荐**)
新版本的ummer框架中定义了一级api用于调用原生服务。在html页面中引入summer.js. 
####  使用打开相机服务的示例代码：     
          summer.openCamera({
            callback : function(sender, args){
            alert(typeof args); //object
            alert(typeof(args.imgPath)); //string
            alert(args.imgPath);
            $('.pic').attr('src',args.imgPath);
            }
         });
    
####  调用生成二维码服务的示例代码：
      var twocodepath=summer.generateQRCode({
           size : 30,//二维码正方形的宽高
           content : "你好！"//生成二维码所需的源文字 string类型
       });
       var qq = twocodepath;		//string 图片路径
       $('.pic').attr('src',qq);
### 兼容模式
新版本的summer框架对旧版本的summer框架调用原生服务的方法做了兼容，依然可以使用，但是不推荐。在html页面中引入summer.js 的同时，必须要引入**'Frameworks/iuapmobile.frameworks.core.js'**。
#### 兼容模式使用打开相机服务的示例代码：
         $camera.open({
		callback : function (sender, args){
			alert(typeof(args.imgPath)); //string
			alert(args.imgPath);
			$('.pic').attr('src',args.imgPath);
		  }
	  });
#### 兼容模式使用生成二维码服务的示例代码：
        var twocodepath=$scanner.generateQRCode({
               size : 30,//二维码正方形的宽高
	       content : "text"//生成二维码所需的源文字 string类型
	 });
	var qq = twocodepath;		//string 图片路径 
	$('.pic').attr('src',qq);

### 兼容模式与标准模式api对比
| 兼容模式  | 标准模式  |
| :------------: | :------------: |
| $device.getTimeZoneID | (可选值),设置图片为响应式  |
|  img-circle | (可选值),设置图片为圆形  |
|  um-img-thumbnail | (可选值),设置图片带边框  |
| um-rounded  |   (可选值),设置图片为微圆角效果|
