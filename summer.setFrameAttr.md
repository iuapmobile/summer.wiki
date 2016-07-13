设置frame属性

### 语法
setFrameAttr({params})

### params

#### id：
类型：字符串  
默认值：无  
描述：frame 名称  

#### bounces：
类型：布尔  
默认值：无  
描述：（可选项）页面是否弹动  

#### hidden：
类型：布尔  
默认值：无  
描述：（可选项）本 frame 是否隐藏（隐藏即从屏幕上移除，但不销毁）  

#### bgColor：
类型：字符串  
默认值：无  
描述：（可选项）背景色，支持图片和颜色，格式为#ffffff，图片支持相对路径  

#### scrollToTop：  
类型：布尔  
默认值：无  
描述：（可选项）当点击状态栏，页面是否滚动到顶部。若当前屏幕上不止一个页面的 scrollToTop 属性为 true，则所有的都不会起作用。只iOS有效  

#### vScrollBarEnabled：
类型：布尔  
默认值：无  
描述：（可选项）是否显示垂直滚动条  

#### hScrollBarEnabled：
类型：布尔  
默认值：无  
描述：（可选项）是否显示水平滚动条  

#### scaleEnabled：
类型：布尔  
默认值：无  
描述：（可选项）页面是否可以缩放  

#### rect：
类型：JSON 对象  
默认值：无  
描述：（可选项）窗口区域  
内部字段：  
    {
        x:0,                 //左上角x坐标
        y:0,                 //左上角y坐标
        w:320,               //宽度，若传'auto'，页面从x位置开始自动充满父页面宽度
        h:480                //高度，若传'auto'，页面从y位置开始自动充满父页面高度
    }

#### softInputMode：
类型：字符串  
默认值：无  
描述：（可选项）当键盘弹出时，输入框被盖住时，当前页面的调整方式，详见键盘弹出页面调整方式常量；只iOS有效，Android请在 config.xml 里面配置并云编译使用  

### 示例代码 

    summer.setFrameAttr({
        id: 'page2',
        rect: {
            x: 0,
            y: 0,
            w: 320,
            h: 480
        },
        bounces: true,
        bgColor: '#fff',
        vScrollBarEnabled: true,
        hScrollBarEnabled: true
    });

### 补充说明

设置 frame 属性

### 可用性

iOS系统，Android系统

可提供的1.0.0及更高版本