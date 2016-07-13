设置 window 属性

### 语法
setWinAttr({params})

### params

#### bounces：

类型：布尔  
默认值：无  
描述：（可选项）页面是否弹动  

####bgColor：
类型：字符串  
默认值：无  
描述：（可选项）背景色，支持图片和颜色，格式为#fff、#ffffff、rgba(r,g,b,a)等，图片路径支持相对路径  

####scrollToTop：  
类型：布尔  
默认值：无  
描述：（可选项）当点击状态栏，页面是否滚动到顶部。若当前屏幕上不止一个页面的scrollToTop属性为true，则所有的都不会起作用。只iOS有效  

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

#### slidBackEnabled：
类型：布尔  
默认值：无  
描述：（可选项）是否支持滑动返回。iOS7.0及以上系统中，在新打开的页面中向右滑动，可以返回到上一个页面，该字段只iOS有效  

#### softInputMode：
类型：字符串  
默认值：无  
描述：（可选项）当键盘弹出时，输入框被盖住时，当前页面的调整方式，详见键盘弹出页面调整方式常量；只iOS有效，Android请在 config.xml 里面配置  

### 示例代码

    api.setWinAttr({
        bounces: true,
        bgColor: '#fff',
        vScrollBarEnabled: true,
        hScrollBarEnabled: true,
        scaleEnabled: true,
        slidBackEnabled: true
    });  

### 补充说明

无

### 可用性

iOS系统，Android系统

可提供的1.0.0及更高版本