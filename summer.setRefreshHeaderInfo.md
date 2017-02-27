###
显示顶部下拉刷新组件，页面必须设置为弹动。    
    
### 1、语法　
    
    summer.setRefreshHeaderInfo({params}, callback(ret))    
        
### 2、params

#### autoRefresh：(重要)
* 类型：布尔   
* 默认值：false
* 描述：（可选项）如果设置为true，则会自动触发下拉操作，下拉完成后触发callback。默认不自动下拉

#### visible：
* 类型：布尔   
* 默认值：true
* 描述：（可选项）是否可见

#### loadingImg：
* 类型：字符串
* 默认值：旋转箭头图片
* 描述：（可选项）上拉下拉时的图片地址

#### bgColor：
* 类型：字符串
* 默认值：rgba(187, 236, 153, 1.0)
* 描述：（可选项）背景颜色

#### textColor：
* 类型：字符串
* 默认值：rgba(109, 128, 153, 1.0)
* 描述：（可选项）文本颜色

#### textDown：
* 类型：字符串
* 默认值：下拉可以刷新...
* 描述：（可选项）下拉文字描述

#### textUp：
* 类型：字符串
* 默认值：松开可以刷新...
* 描述：（可选项）松开时文字描述

#### textLoading：
* 类型：字符串
* 默认值：加载中...
* 描述：（可选项）加载状态文字描述

#### textTime：
* 类型：字符串
* 默认值：最后更新加日期时间
* 描述：（可选项）更新时间文字描述

#### showTime：
* 类型：布尔
* 默认值：true
* 描述：（可选项）是否显示更新时间

#### callback(ret)
* 类型：function
* 默认值：null
* 描述：（可选项）是否有回调 
        
##### ret：
描述：处于下拉刷新状态的回调

### 3、示例代码
    
    summer.setRefreshHeaderInfo({    
        visible: true,    
        loadingImg: 'img/refresh.png',    
        bgColor: '#ccc',    
        textColor: '#fff',    
        textDown: '下拉刷新...',    
        textUp: '松开刷新...',    
        showTime: true    
    }, function(ret, err) {    
        //通常在这里从服务器加载数据，
        //加载完成后调用summer.refreshHeaderLoadDone()方法恢复组件到默认状态
    
    });
    
### 4、补充说明

下拉刷新

#### 5、可用性

iOS系统，Android系统

可提供的1.0.0及更高版本