打开升级

<font color=#FF8C00>若 window 已存在</font>，则会把该 window 显示到最前面，``如果 url 和之前的 url 有变化``，或者 reload 为 

### 语法
summer.upgrade

### 参数   
#### url：
类型：字符串  
默认值：无  
描述：页面地址，可以为本地文件路径，支持相对路径和绝对路径，也可以为远程地址即http(s)互联网网址路径
### 示例代码  
    summer.upgrade({
        id: 'page1',
        url: 'html/page1.html',
        pageParam: {
            name: 'test'
        }
    });

### 补充说明  

该方法支持    
iOS系统，Android系统  
 