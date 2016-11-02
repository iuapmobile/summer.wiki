## 警告框
### UM.alert(option);
#### option
######  框架中option默认为一个json对象其值设置为：
       {
          title: window.location.host || "",
          text: "",
          btnText: ["取消", "确定"],
          overlay: true,
          duration：2000，
          cancle: function() {},
          ok: function(data) {}
       }
+ **title**:   string 摸态框的标题；
+ **text**:    string 摸态框的内；
+ **btnText**:  array 按钮名称，**成对出现**；
+ **overlay**: bealoon 是否显示遮罩层，true 为显示；false 不显示，默认为true；
+ **duration**: number 提示框持续的时间，默认为2000（ms）；
+ **cancle**:  function 点击取消按钮执行的回调函数；
+ **ok**:      function 点击确定按钮执行的回调函数；

option为必填值，可以为字符串，也可以是个json对象。当为字符串的时候，默认字符串为摸态框的title属性值；为json对象的时候，需要根据不同的摸态框传如不同的值。
###### 示例代码：
      UM.alert({
           title: '您点击了警示框按钮',
           btnText: ["取消", "确定"],
           overlay: true,
           ok: function () {
             $this.parent().next().children('.form-control').val('已点击');
           }
       });
title与text均可为警示内容，两者最少出现一个值。
