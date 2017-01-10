##使用iuap开发平台生成webapp说明  
###webapp介绍
通过iuap开发平台生成的webapp，是把代码放在服务器端，原生服务放在客户端的应用，它是可以通过浏览器预览，也可以调用原生服务的混合应用。传统webapp的代码放在服务器端，通过h5的方法开发，是不能调用原生服务的。

###具体开发步骤
####1、搭建本地服务器
以Tomcat为例，服务器是一个免费的开放源代码的Web应用服务器，属于轻量级应用服务器。
####2、代码结构创建
把项目代码文件发在webapps文件下，可以有多个项目，如图。
![](http://123.103.9.204:8081/portal/upload/doc/20170110/20170110102050694.png)
####3、cordova目录结构创建
为了能够跨平台操作，我们针对了ios和android引入了不同的cordova服务。按照开发规范，在项目中创建cordova的文件夹，并在cordova文件夹中建立ios和android文件夹。
![](http://123.103.9.204:8081/portal/upload/doc/20170110/20170110104053679.png)
####4、引入cordova服务
在studio中的native下找ios和android目录下的www目录中的plugins,cordova.js和cordova_plugins.js复制到相应的ios和android文件夹下，如图。
![](http://123.103.9.204:8081/portal/upload/doc/20170110/20170110105530882.png)

####5、通过iuap工作平台生成webapp
要用iuap工作平台工具打包，生成webapp，页面的代码都在服务器端，studio中的可以不放代码，也可以调用原生服务方法，如图。
![](http://123.103.9.204:8081/portal/upload/doc/20170110/20170110111017991.png)
        
     

          