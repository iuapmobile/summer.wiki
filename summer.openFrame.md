打开 frame

若 frame 已存在，则会把该窗口显示到最前面并显示，如果 url 和之前的 url 有变化，或者 reload 为 true 时，页面会刷新。
默认frame具有以下特性：
* 默认打开的frame是不能上下拉动的。设置了setFreshHeaderInfo和setFreshFooterInfo后可以下拉上动。    
* 默认打开的frame是有回弹效果的，即bounce为true，如果不想有此效果可以显式的设置为false。    
* 默认打开的frame的hidden属性是false，及显示状态，除非使用setFrameAttr来设置hidden为true。
    
    
frame具备如下特性：    
* 当打开一个指定id的frame的时候，如果这个frame在此之前被open过，则不重新创建实例，而仅仅是将frame显示在手机屏幕的最前端。
* 打开（open）一个hidden为true的frame的时候，frame显示，同时hidden的值变更为false  
 
* 此方法对 frameGroup 里面的 frame 不起作用

### 语法
openFrame({params})

### params

#### id：

类型：字符串  
默认值：无  
描述：frame 的唯一标示，打开一个已经打开过的id的frame时，表示将该frame显示到当前屏幕  

#### url：
类型：字符串  
默认值：无  
描述：页面地址，可以为本地文件路径，支持相对路径和绝对路径，也可以为远程地址，如http(s)网址    

#### pageParam：
类型：JSON 对象  
默认值：无  
描述：（可选项）页面参数，在新页面通过 summer.pageParam 获取  

#### bounces：
类型：布尔  
默认值：若在 config.xml 里面配置了 pageBounce，则默认值为配置的值，否则为 true  
描述：（可选项）页面是否弹动  安卓不支持

#### bgColor：
类型：字符串  
默认值：若在 config.xml 里面配置了 frameBackgroundColor，则默认值为配置的值，否则透明  
描述：（可选项）背景色，支持图片和颜色，格式为#ffffff，图片路径支持支持相对路径  

#### opaque：
类型：字符串  
默认值：true，不透明  
描述：非透明，（可选项）设置为false即为否透明，  

#### scrollToTop：
类型：布尔
默认值：true
描述：（可选项）当点击状态栏，页面是否滚动到顶部。若当前屏幕上不止一个页面的 scrollToTop 属性为 true，则所有的都不会起作用。只iOS有效
#### vScrollBarEnabled：
类型：布尔  
默认值：true  
描述：（可选项）是否显示垂直滚动条  

#### hScrollBarEnabled：  
类型：布尔
默认值：true
描述：（可选项）是否显示水平滚动条

#### scaleEnabled：
类型：布尔  
默认值：false  
描述：（可选项）页面是否可以缩放  

#### rect or position：
类型：JSON 对象
默认值：如果没有该参数时则新打开的frame充满整个父页面    
描述：（可选项）frame 的位置和大小，设置 margin 后，在不同手机上面会保持与父页面的各方向边距一致，而中间区域会自动扩充。  
内部字段:    
    
    #### 用法1：frame为固定大小    
    {    
        left:0,             //左上角x坐标，左边距离父win的距离    
        top:0,             //左上角y坐标，上边距离父win的距离            
        width:320,           //宽度，若传'auto'，页面从x位置开始自动充满父页面宽度    
        height:480            //高度，若传'auto'，页面从y位置开始自动充满父页面高度       
    }    
    
    #### 用法2：frame为宽高为auto，或width、height未指定   
    {    
        left:0,                 //左上角x坐标，左边距离父win的距离    
        top:44,                  //左上角y坐标，上边距离父win的距离            
        width:'auto',           //宽度，若传'auto'，页面从left位置开始自动充满父页面宽度    
        height:'auto'           //高度，若传'auto'，页面从top位置开始自动充满父页面高度       
    }    
    或
    {    
        left:0,                 //左上角x坐标，左边距离父win的距离    
        top:44,                  //左上角y坐标，上边距离父win的距离                   
    }   
    
    
    #### 用法2：frame为弹性大小，外边距（父win）为固定大小    
    {    
        top:20,    
        buttom:20,    
        left:10,    
        right:10    
    }    
    
    #### 特别说明：top、buttom、left、right和width、height同时设置时，以top、buttom、left、right为准
        最高优先级   top、bottom、left、right          
        第二优先级   top、left、width、height       
                    top、right、width、height    
                    bottom、left、width、height    
                    bottom、right、width、height    
       
#### showProgress：
类型：布尔  
默认值：false  
描述：（可选项）是否显示等待框，此参数即将废弃，使用 progress 参数代替。若传了 progress 参数，此参数将忽略  

#### progress：
类型：JSON 对象    
默认值：无    
描述：（可选项）页面加载进度配置信息，若不传则无加载进度效果   
内部字段：  
    
        {    
            type:"",                //加载进度效果类型，默认值为default，取值范围为default|page，default等同showProgress参数效果；为page时，进度效果为仿浏览器类型，固定在页面的顶部    
            title:"",               //type为default时显示的加载框标题    
            text:"",                //type为default时显示的加载框内容    
            color:""                //type为page时进度条的颜色，默认值为#45C01A，支持#FFFFFF格式    
        }     
    
#### reload：
类型：布尔   
默认值：false  
描述：（可选项）页面已经打开时，是否重新加载页面  

#### softInputMode：  
类型：字符串  
默认值：auto  
描述：（可选项）当键盘弹出时，输入框被盖住时，当前页面的调整方式，详见键盘弹出页面调整方式常量；只iOS有效，Android请在 config.xml 里面配置并编译使用  

#### animation：  
类型：JSON 对象  
默认值：无  
描述：（可选项）动画参数，不传时无动画，type：动画类型，subType：动画子类型。
[_点击这里查看动画参数的详细定义_](https://github.com/iuapmobile/summer/wiki/summer.animation)      
内部字段： 
     
        {
            type:"none",                //动画类型（详见动画类型常量）
            subType:"from_right",       //动画子类型（详见动画子类型常量）
            duration:300                //动画过渡时间，默认300毫秒
        }     
    
具体参见openWin里定义的动画类型、动画子类型    
    
    
    
    
### 示例代码

    summer.openFrame({
        id: 'page2',    
        url: './page2.html',    
        rect: {    
            left: 0,    
            top: 0,    
            width: 320,    
            height: 480    
        },    
        pageParam: {    
            name: 'test'    
        },    
        bounces: true,    
        bgColor: '#e3e3e3',    
        vScrollBarEnabled: true,    
        hScrollBarEnabled: true    
    });    
 
### 补充说明
无

### 可用性
iOS系统，Android系统  
可提供的1.0.0及更高版本