##将iuapmobile工程发布成webapp  
###webapp介绍
iuap mobile开发平台默认开发的是混合应用。同时也支持将工程发布成webApp。    
什么是webapp？就是将移动项目中的html，js，css、图片等代码资源部署在服务器端，通过studio编译打包成一个app进行访问这些页面资源，而app本身内部是没有任何Html、js、css等资源，这种应用称之为webApp。       
通过iuap mobile开发的webApp可以像混合应用一样调用各种原生服务API。一般传统意义上的webapp都是基于系统（ios 或 Android）浏览器访问，这种方式是不支持直接调用原生服务的。     


###webapp的优势
最大的好处就是更新app无需升级安装客户端。有新版本时，只需更新服务器端的web页面即可，客户端APP访问就同访问一般网站议一样。

###如何发布webApp
以Tomcat为例，将一个开发完毕的iuaomobile项目发布成webApp需要如下步骤：
####第一步、搭建本地服务器
搭建Tomcat本地服务器
####第二步、项目服务器端部署
#####（1）创建webApp项目文件夹
webapps文件下创建项目文件夹（以test项目为例），可以有多个项目文件，然后在studio中的native下找ios和android目录下的www目录中除去的plugins,cordova.js和cordova_plugins.js的所有文件复制到test文件中，如图。
![](http://123.103.9.204:8081/portal/upload/doc/20170110/20170110104053679.png)
#####（2）cordova服务处理
为了能够跨平台操作，我们针对了ios和android引入了不同的cordova服务。按照开发规范，在项目中创建cordova的文件夹，并在cordova文件夹中建立ios和android文件夹。
![](http://123.103.9.204:8081/portal/upload/doc/20170110/20170110104053679.png)
#####（3）部署cordova相关资源
在studio中的native下找ios和android目录下的www目录中的plugins,cordova.js和cordova_plugins.js复制到相应的ios和android文件夹下，如图。
![](http://123.103.9.204:8081/portal/upload/doc/20170110/20170110105530882.png)

####第三步、通过iuap工作平台生成webapp
更改项目中的config.xml中的启动页，如图红线位置是实际的包含域名的首页地址。    
![](http://123.103.9.204:8081/portal/upload/doc/20170110/20170110111017991.png)    
使用iuapmobile开发平台进行编译打包，生成webapp，安装启动即可。    
说明： 实际上打包后的app可以不包含任何html等，因为所有访问的html都请求自服务器端的。
       

        
     

          
