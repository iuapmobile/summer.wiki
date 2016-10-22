## summer.writeFile()
写缓存数据和缓存文件
### 语法：
    summer.writeFile(filePath, content);
### 参数：
+ **filePath**：String 缓存文件的路径；
+ **content**： 缓存的内容可以为任何类型的值；



### 示例代码：
     function test1(){
        summer.writeFile('qq',{name:"张三"})
     }
    function test2(){
         summer.writeFile('qq2',‘你好’)
     }
### [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qCache)