##summer是与电话、短信、邮件相关的服务对象
### summer.callPhone()
    打电话
##### 示例代码
    summer.callPhone("139***")
### summer.sendMsg ()
    发短信服务，支持群发短信
##### 示例代码
    summer.sendMsg({
       "tel" : "139***,1397***",//电话号码
       "body" : "hello"//短信内容
    })
### summer.sendMail ()
    发邮件服务，支持群发邮件
##### 示例代码
    summer.sendMail({
       "receive" : "wwww@qq.com,lll@163.com"，//收件人
       "title" : "hello",//邮件主题
       "content" : "欢迎使用UAP Mobile"//邮件内容
    })
## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qTel)