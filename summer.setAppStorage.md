## summer.setStorage()
写缓存数据（app级，关闭app应用，清除缓存）。
### 语法：
    summer.setAppStorage(key，value)；

### 参数：
+ **key**：写入缓存的数据的键名；
+ **value**：写入缓存的数据的键值；

### 示例代码：
     function test(){
        var qq=summer.setAppStorage('qq',123)
     }
    
### [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/summerTest/storage)