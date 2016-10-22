## summer.notify();
#####  提醒服务
### 语法：
     summer.notify({
        "sendTime" : "",
        "sendBody" : "",
        "icon" : ""
    });
+ **sendTime**：设置提醒的时间；
+ **sendBody**：设置提醒的内容；
+ **icon**： 设置提醒的图片地址；



### 示例代码：
    summer.notify({
        "sendTime" : "2016-11-03 13:54:30",
        "sendBody" : "您设置了消息提醒事件",
        "icon" : "app.png"
    });
### [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qDevice)