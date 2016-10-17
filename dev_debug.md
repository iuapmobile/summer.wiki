summer项目调试需要三步

* 第一步、设置工程中的config文件下的配置文件为调试
找到application.properties文件，在最后添加一句   
     
    #启用调试
    WebContentsDebuggingEnabled=true
    


* 第二步、重新编译打包
重新打包后安装手机后进行调试即可



* 第三步、使用chrome浏览器的inspect的进行调试
不会chrome的inspect的调试功能？你out了，这么强大的功能居然不知道？给出几个链接自己看吧，是个开发都应用掌握的哦！
http://blog.csdn.net/byc233518/article/details/52437498    
http://www.cnblogs.com/terrylin/p/4606277.html    
http://www.cnblogs.com/meitian/p/5030978.html    

也可以去google、百度关键字 chrome inspect
