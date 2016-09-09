打开 frame 组

frame 组打开后，当前页面加载完成后，页面会预加载后面指定个数页面
### 语法
openFrameGroup({params}, suceesFn , errFn)
#### params

##### id：
* 类型：字符串
* 默认值：无
* 描述：frame 组id 

##### background：
* 类型：字符串
* 默认值：无
* 描述：（可选项）frame 组背景，颜色（#fff,#ffffff,rgba(r,g,b,a)）或图片（支持文件路径协议和相对路径）

##### scrollEnabled：
* 类型：布尔
* 默认值：true
* 描述：（可选项）frame 组是否能够左右滚动

#### position：
* 类型：JSON 对象
* 默认值：充满整个父页面
* 描述：（可选项）frameGroup 的位置和大小，设置 margin 后，在不同手机上面会保持与父页面的各方向边距一致，而中间区域会自动扩充。    
    
#### 内部字段：       
    
    {        
        left:0,             //左上角x坐标    
        top:0,             //左上角y坐标    
        width:320,           //宽度，若传'auto'，页面从x位置开始自动充满父页面宽度    
        height:480，          //高度，若传'auto'，页面从y位置开始自动充满父页面高度    
    
    
        marginLeft:0,    //相对父window左外边距的距离    
        marginTop:0,    //相对父window上外边距的距离     
        marginBottom:0,    //相对父window下外边距的距离   
        marginRight:0    //相对父window右外边距的距离    
    }   
     
#### index：
* 类型：数字
* 默认值：0
* 描述：（可选项）默认显示的页面索引

#### preload：
* 类型：数字
* 默认值：1
* 描述：（可选项）预加载的 frame 个数，默认加载当前页后面一个

#### frames：
* 类型：数组
* 默认值：无
* 描述：frame 数组  
      
#### 内部字段    
    [{    
        id:'',                  //frame id，字符串类型，不能为空字符串    
        url:'',                  //页面地址，字符串类型    
        pageParam:{},           //（可选项）页面参数，页面中可以通过api.pageParam获取，JSON对象
        bounces:true,               //（可选项）是否弹动，布尔型，默认值：若在 config.xml 里面配置了pageBounce，则默认值为配置的值，否则为false    
        bgColor:'#fff',           //（可选项）背景色，支持图片和颜色    
        scrollToTop:true         //（可选项）当点击状态栏，页面是否滚动到顶部。若当前屏幕上不止一个页面的scrollToTop属性为true，则所有的都不会起作用。默认值：true。只iOS有效    
        vScrollBarEnabled:true,    //（可选项）是否显示垂直滚动条，布尔型，默认值：true     
        hScrollBarEnabled:false,   //（可选项）是否显示水平滚动条，布尔型，默认值：false    
        scaleEnabled:true,         //（可选项）页面是否可以缩放，布尔型，默认值：false    
        allowEdit:false,           //（可选项）是否允许长按页面时弹出选择菜单    
        softInputMode:'auto'       //（可选项）当键盘弹出时，输入框被盖住时，当前页面的调整方式，参考键盘弹出页面调整方式常量，只iOS有效    
    }]    

#### callback(ret, err)
##### ret：
* 类型：JSON 对象
* 描述：当前显示在屏幕上的 frame 变化时会回调
    
#### 内部字段：
    
    {    
        id:'',         //当前 frame id    
        index:0        //当前 frame 索引    
    }    
    
    
    
    
### 示例代码   
     
    summer.openFrameGroup({     
        id: 'group1',    
        background: '#fff',    
        scrollEnabled: false,    
        position: {    
            top: 0,    
            left: 0,    
            width: 'auto',    
            height: 'auto'    
        },    
        index: 0,    
        frames: [{    
            id: 'frame1',    
            url: 'frame1.html',    
            bgColor: '#fff',    
            hidden: true
        }, {    
            id: 'frame2',    
            url: 'frame2.html',    
            bgColor: '#fff',     
            hidden: false       
        }, {    
            id: 'frame2',    
            url: 'frame2.html',    
            bgColor: '#fff',    
            hidden: true    
        }]    
    }, function(ret, err) {    
        var index = ret.index;    
    });     
    
### 补充说明
无
openFrameGroup的时候默认按照数组的有序顺序打开，数组中最后的frame显示在最上面。    
如果frame中设置了hidden属性，则hidden属性的值优先级最高    
最后打开的非隐藏frame显示在最上层     

### 可用性
iOS系统，Android系统    
可提供的1.0.0及更高版本    