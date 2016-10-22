## summer.saveContact()
##### 保存联系人到通讯录
### 语法：
      summer.saveContact({
        tel : "", //手机号码
        employeename : "", //联系人名称
        jobname : "", //职位
        orgname : "", //部门名称
        address : "", //单位地址
        email : "", //邮箱
        officetel : ""//办公电话
     });
+ **tel**：联系人的手机号码；
+ **employeename **：联系人名称；
+ **jobname **：联系人职位；
+ **orgname **：联系人部门名称；
+ **address **：联系人地址；
+ **email **：联系人邮箱；
+ **officetel **：联系人办公电话；



### 示例代码
     summer.saveContact({
        "tel" : "13911111111",
        "employeename" : "张三",
        "jobname" : "职员",
        "orgname" : "开发部",
        "address" : "北京市海淀区***",
        "email" : "zhangsan@yonyou.com",
        "officetel" : "6243111"
     })
### [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qDevice)