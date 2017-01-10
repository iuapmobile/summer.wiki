##使用iuap开发平台生成webapp说明  
###webapp介绍
通过iuap开发平台生成的webapp，是把html，js，css代码放在服务器端，原生服务打包成app安装在客户端，通过app访问服务器端的页面并且也能调用原生服务的webapp应用。传统的基于浏览器访问的webapp，是不能调用原生服务的。

###以Tomcat为例的开发步骤
####1、搭建本地服务器
搭建Tomcat本地服务器
####2、项目的创建
webapps文件下创建项目文件夹（以test项目为例），可以有多个项目文件，然后在studio中的native下找ios和android目录下的www目录中除去的plugins,cordova.js和cordova_plugins.js的所有文件复制到test文件中，如图。
![](http://123.103.9.204:8081/portal/upload/doc/20170110/20170110121045022.png)
####3、cordova目录结构创建
为了能够跨平台操作，我们针对了ios和android引入了不同的cordova服务。按照开发规范，在项目中创建cordova的文件夹，并在cordova文件夹中建立ios和android文件夹。
![](http://123.103.9.204:8081/portal/upload/doc/20170110/20170110104053679.png)
####4、引入cordova服务
在studio中的native下找ios和android目录下的www目录中的plugins,cordova.js和cordova_plugins.js复制到相应的ios和android文件夹下，如图。
![](http://123.103.9.204:8081/portal/upload/doc/20170110/20170110105530882.png)

####5、通过iuap工作平台生成webapp
要用iuap工作平台工具打包，生成webapp，页面的代码都在服务器端，studio中的可以不放代码，也可以调用原生服务方法，如图红线位置是实际的域名地址。
![](http://123.103.9.204:8081/portal/upload/doc/20170110/20170110111017991.png)
        
     

          