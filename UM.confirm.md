## 确认对话框
### UM.confirm(option);
#### option
######  框架中option默认为一个json对象其值设置为：
       {
          title: window.location.host || "",
          text: "",
          btnText: ["取消", "确定"],
          overlay: true,
          cancle: function() {},
          ok: function(data) {}
       }
+ **title**:   string 摸态框的标题；
+ **text**:    string 摸态框的内；
+ **btnText**:  array 按钮名称，**成对出现**；
+ **overlay**: bealoon 是否显示遮罩层，true 为显示；false 不显示，默认为true；
+ **cancle**:  function 点击取消按钮执行的回调函数；
+ **ok**:      function 点击确定按钮执行的回调函数；

option为必填值，可以为字符串，也可以是个json对象。当为字符串的时候，默认字符串为摸态框的title属性值；为json对象的时候，需要根据不同的摸态框传如不同的值。
在使用中不介绍option为字符串格式。
###### 示例代码：
     UM.confirm({
              title: '友情提示：',
              text: '您确定要更改按钮颜色吗？',
              btnText: ["cancle", "ok"],
              overlay: true,
              ok: function () {
                  $this.css('backgroundColor', 'red');
              },
              cancle: function () {
                  $this.css('backgroundColor', '#007aff');
              }
     });