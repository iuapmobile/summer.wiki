打开window

<font color=#FF8C00>若 window 已存在</font>，则会把该 window 显示到最前面，``如果 url 和之前的 url 有变化``，或者 reload 为 true 时，页面会刷新，但是该 window 里面已经打开的 frame 等不会移除

若当前正在进行 openWin、closeWin 等带动画过渡的 window 操作，调用此方法会失效

### 语法
openWin({params})

### params

#### id：

类型：字符串  
默认值：无  
描述：window 名字，不能为空字符串    
    
#### url：
类型：字符串  
默认值：无  
描述：页面地址，可以为本地文件路径，支持相对路径和绝对路径，也可以为远程地址即http(s)互联网网址路径


#### isKeep：
类型：布尔型  
默认值：无  
描述：打开一个新win的同时，老的win要不要关闭，默认为true

#### pageParam：
类型：JSON 对象  
默认值：无  
描述：（可选项）页面参数，新页面中可以通过 summer.pageParam 获取

#### bounces：
类型：布尔  
默认值：若在 config.xml 里面配置了pageBounce，则默认值为配置的值，否则为 false  
描述：（可选项）页面是否弹动  


#### bgColor：
类型：字符串  
默认值：若在 config.xml 里面配置了 windowBackground，则默认值为配置的值，否则透明  
描述：（可选项）背景色，支持图片和颜色，格式为 #ffffff；图片路径支持支持相对路径  

#### reload：
类型：布尔  
默认值：false  
描述：（可选项）页面已经打开时，是否重新加载页面，重新加载页面后 summerready 方法将会被执行  

#### softInputMode：
类型：字符串  
默认值：auto  
描述：（可选项）当键盘弹出时，输入框被盖住时，当前页面的调整方式，详见键盘弹出页面调整方式常量；只iOS有效，Android请在 config.xml 里面配置。  
    
#### fullScreen：
类型：布尔型  
默认值：false  
描述：（可选项）打开的window是否全屏显示。如果没有该参数，则默认不全屏。
    
#### statusBarAppearance：
类型：布尔型  
默认值：true  
描述：（可选项）打开的window是否显示手机的状态条。如果没有该参数，则默认显示状态条。
    
##### fullScreen和statusBarAppearance的组合
fullScreen为true    
      statusBarAppearance为true，状态条和导航栏会显示重叠，需通过summer.fixedStatusBar方法来调整导航栏的位置达到想要的正确效果        
      statusBarAppearance为false，全屏，状态条也不显示，一般全屏页面都是此情况     
     
fullScreen为false    
      statusBarAppearance为true，    不全屏，显示状态条，默认状态    
      statusBarAppearance为false，    不全屏，并且不显示状态条，手机屏幕顶部会空出状态条的区域    
                

#### statusBarStyle：
类型：字符串型  
默认值：无
描述：（可选项）设置打开window的状态条的样式，取值为"light" 或 "dark"。如果没有该参数，则取系统默认值。
    
#### screenOrientation：
类型：字符串型    
默认值： portrait
描述：（可选项）设置打开window以横屏或竖屏显示，取值为"landscape"（横屏） 或 "portrait"（竖屏）。如果没有该参数，则取系统默认值。







#### useWKWebView：(暂不支持)
类型：布尔  
默认值：false  
描述：（可选项）是否使用WKWebView来加载页面，只支持iOS8.0及以上系统。WKWebView是iOS8新出的WebKit库中的控件，相比于以前的UIWebView，在性能和功能等方面都有所提升。注意使用WKWebView后，localStorage可能不能和其它未使用WKWebView加载的页面通用。

#### scrollToTop：(暂不支持)
类型：布尔  
默认值：false  
描述：（可选项）当点击状态栏，页面是否滚动到顶部。若当前屏幕上不止一个页面的 scrollToTop 属性为 true，则所有的都不会起作用。只 iOS 有效 
 
#### vScrollBarEnabled：
类型：布尔  
默认值：true  
描述：（可选项）是否显示垂直滚动条  

#### hScrollBarEnabled：(暂不支持)
类型：布尔  
默认值：true  
描述：（可选项）是否显示水平滚动条  

#### scaleEnabled：(暂不支持)
类型：布尔  
默认值：false  
描述：（可选项）页面是否可以缩放  

#### slidBackEnabled：(暂不支持)
类型：布尔  
默认值：true  
描述：（可选项）是否支持滑动返回。iOS7.0及以上系统中，在新打开的页面中向右滑动，可以返回到上一个页面，该字段只 iOS 有效  

#### slidBackType：(暂不支持)
类型：字符串
默认值：full
描述：（可选项）当支持滑动返回时，设置手指在页面右滑的有效作用区域。取值范围（full:整个页面范围都可以右滑返回，edge:在页面左边缘右滑才可以返回），该字段只iOS有效  

#### animation：
类型：JSON 对象  
默认值：无  
描述：（可选项）动画参数，不传时使用默认动画movein，type：动画类型，subType：动画子类型。      
[_点击这里查看详情_](https://github.com/iuapmobile/summer/wiki/summer.animation)    
内部字段：
     
    {     
        type:"none",                //动画类型（详见动画类型常量）    
        subType:"from_right",       //动画子类型（详见动画子类型常量）    
        duration:300                //动画过渡时间，默认300毫秒    
    }      
    
##### 动画类型
打开 window 或打开 widget 时的动画类型，Android 部分动画不支持，字符串类型    
取值范围    
    
    none            //无动画效果    
    push            //新视图将旧视图推开     
    movein            //新视图移到旧视图上面    
    fade            //交叉淡化过渡（不支持过渡方向）    
    flip            //翻转效果    
    reveal            //将旧视图移开,显示下面的新视图      
    ripple            //滴水效果（不支持过渡方向）         
    curl            //向上翻一页        
    un_curl            //向下翻一页        
    suck            //收缩效果（不支持过渡方向）         
    cube            //立方体翻滚效果   
         
可用性      
iOS系统，Android系统（flip，ripple，curl，un_curl，suck，cube 类型不支持）       
    
    
#####动画子类型    
动画子类型，字符串类型    
部分动画如 fade 可能没有过渡方向    
取值范围
        
    from_right        //从右边开始动画    
    from_left        //从左边开始动画    
    from_top        //从顶部开始动画    
    from_bottom        //从底部开始动画   
      
可用性    
iOS系统，Android系统（仅限于from_right，from_left）    
        

#### progress：(暂不支持)
类型：JSON 对象  
默认值：无  
描述：（可选项）页面加载进度配置信息，若不传则无加载进度效果  
内部字段：    
    {
        type:"",                //加载进度效果类型，默认值为 default，取值范围为 default|page，default 等同于 showProgress 参数效果；为 page 时，进度效果为仿浏览器类型，固定在页面的顶部
        title:"",               //type 为 default 时显示的加载框标题
        text:"",                //type 为 default 时显示的加载框内容
        color:""                //type 为 page 时进度条的颜色，默认值为 #45C01A，支持#FFF，#FFFFFF, rgb(255,255,255), rgba(255,255,255,1.0)等格式
    }  

#### delay：(暂不支持)
类型：数字  
默认值：0  
描述：（可选项）window 显示延迟时间，适用于将被打开的 window 中可能需要打开有耗时操作的模块时，可延迟 window 展示到屏幕的时间，保持 UI 的整体性  


#### allowEdit：(暂不支持)  
类型：布尔
默认值：false
描述：（可选项）是否允许长按页面时弹出选择菜单  



### 示例代码  
    summer.openWin({
        id: 'page1',
        url: 'html/page1.html',
        pageParam: {
            name: 'test'
        }
    });

#### 补充说明  

iOS系统，Android系统  
 