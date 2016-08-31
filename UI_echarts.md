## ECharts图表开发说明
### ECharts介绍
   本次开发依赖于第三方插件--ECharts（一个纯 Javascript 的图表库，可以流畅的运行在 PC 和移动设备上，兼容当前绝大部分浏览器   （IE8/9/10/11，Chrome，Firefox，Safari等），底层依赖轻量级的 Canvas 类库 ZRender，提供直观，生动，可交互，可高度个性化定制的数据可视 化图表。）
###具体使用方法
 				 
在绘图前我们需要为 ECharts 准备一个具备高宽的 DOM 容器。如下
    <body>
    <div id="main" style="width: 600px;height:400px;"></div>
    </body>
    var y = $summer.offset($summer.byId('header')).h;
    var width=$summer.offset(document.getElementsByTagName("body")[0]).w;  
    var height = $summer.offset($summer.byId('main')).h
    $summer.fixIos7Bar($summer.byId('header'));
    var height2 = $summer.offset($summer.byId('main')).h
    //alert("height="+height+"        height2="+height2);
    summer.openFrame({
        name: 'main',
        url: 'html/main.html',
        bounces: true,
        rect: {
            x: 0,
            y: y,
            w: width,
            h: height2***//注意不能使用height***
        }
    });
