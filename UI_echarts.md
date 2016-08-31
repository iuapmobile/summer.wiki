## ECharts图表开发说明
### ECharts介绍

   本次开发依赖于第三方插件--ECharts(一个纯 Javascript 的图表库，可以流畅的运行在 PC 和移动设备上，兼容当前绝大部分浏览器   (IE8/9/10/11，Chrome，Firefox，Safari等)，底层依赖轻量级的 Canvas 类库 ZRender，提供直观，生动，可交互，可高度个性化定制的数据可视 化图表。)

###具体使用方法

1.从官网   http://echarts.baidu.com/download.html  下载界面选择你需要的版本下载,还可以根据自己的项目需要自定义选择下载，具体详情见官网，本次在iuap mobile平台上绑定的是精简版本，仅包含基础图表。

2.引入Echart，只需要像普通的 JavaScript 库一样用 script 标签引入

    <!DOCTYPE html>
    <html>
    <header>
        <meta charset="utf-8">
        <!-- 引入 ECharts 文件 -->
        <script src="echarts.min.js"></script>
    </header>
    </html>
				 
2.在绘图前我们需要为 ECharts 准备一个具备高宽的 DOM 容器。如下
 
    <body>
    <!-- 为 ECharts 准备一个具备大小（宽高）的 DOM -->
    <div id="main" style="width: 600px;height:400px;"></div>
    </body>
