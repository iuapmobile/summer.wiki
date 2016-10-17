summer工程在新建的时候默认是开启调试功能的。    
如果你的项目比较早，那么可以手动开启调试功能，手动开启summer项目调试需要一步即可。    
在summer工程目录结构中找到config文件下找到application.properties文件，在最后添加一句   
     
    WebContentsDebuggingEnabled=true
    
配置完后，重新编译打包后安装手机后可以使用chrome的inspect功能进行调试
    
    
不会chrome的inspect的调试功能？你out了，这么强大的功能居然不知道？给出几个链接自己看吧，是个开发都应用掌握的哦！    
http://blog.csdn.net/byc233518/article/details/52437498    
http://www.cnblogs.com/terrylin/p/4606277.html    
http://www.cnblogs.com/meitian/p/5030978.html    
http://blog.csdn.net/freshlover/article/details/42528643    
也可以去google、百度关键字 chrome inspect

注意：第一次启用inspect功能时需要翻墙哦