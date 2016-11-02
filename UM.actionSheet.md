## 活动页
### UM.actionsheet(params)；
###### params
    option={
          title: '',
          items: [],
          callbacks: [function () {

          }, function () {

          }]
    }
+ **title:** string 活动页的标题；
+ **items:** array 活动页中的选项，可以添加任意多项；
+ **callbacks:** array 回调函数数组每一项为一个回调函数，**回调函数数组中的每一项对应一个选项，并且个数必须不小于选项的个数**

#### 示例代码：
    $('#main .phone').on('click', function () {
           UM.actionsheet({
               title: '请选择：',
               items: ['拍照', '选取本地图片'],
               callbacks: [function () {
                   alert('拍照')
               }, function () {
                   alert('选取本地图片')
               }]
           });

    })
上述代码实现的是移动端上传头像功能界面，在回调函数数组中编写业务逻辑代码，可实现上传功能。