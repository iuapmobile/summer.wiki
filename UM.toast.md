## 提示框
### UM.toast(option);
#### option
######  框架中option默认为一个json对象其值设置为：
       {
          title: window.location.host || "",
          text: "",
          overlay: true,
          duration：2000，
       }
+ **title**:   string 摸态框的标题；
+ **text**:    string 摸态框的内；
+ **overlay**: bealoon 是否显示遮罩层，true 为显示；false 不显示，默认为true；
+ **duration**: number 提示框持续的时间，默认为2000（ms）；

option为必填值，可以为字符串，也可以是个json对象。当为字符串的时候，默认字符串为摸态框的title属性值；为json对象的时候，需要根据不同的摸态框传如不同的值。
在使用中不介绍option为字符串格式。
###### 示例代码：
       UM.toast({
              title: '友情提示：',
              text: '3秒后消失',
              duration: 3000
       });
提示框的参数比较特殊，需要传入持续时间参数duration，不传值默认为2秒。