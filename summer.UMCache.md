##summer.UNCache是当前本地缓存服务对象，可以用来读写缓存数据
### summer.writeFile()
    summer.writeFile()方法用来写缓存数据和缓存文件
##### 代码演示
    summer.writeFile(key,value)//key为设置缓存的名字，value为设置的缓存内容
### summer.readFile()
    summer.readFile()方法用来读取缓存数据内容
##### 代码演示
    summer.readFile(key)//key为读取缓存的名字，返回结果为缓存内容   
## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qCache)