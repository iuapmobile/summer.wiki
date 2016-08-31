## ECharts图表开发说明
### ECharts介绍

   本次开发依赖于第三方插件--ECharts(一个纯 Javascript 的图表库，可以流畅的运行在 PC 和移动设备上，兼容当前绝大部分浏览器   (IE8/9/10/11，Chrome，Firefox，Safari等)，底层依赖轻量级的 Canvas 类库 ZRender，提供直观，生动，可交互，可高度个性化定制的数据可视 化图表。)

###具体使用方法

1.从官网   http://echarts.baidu.com/download.html  下载界面选择你需要的版本下载,有精简版，普通版，还有完整版，还可以根据自己的项目需要自定义选择下载，具体详情见官网，本次在iuap mobile平台上绑定的是精简版本，仅包含基础图表。

2.引入Echart，只需要像普通的 JavaScript 库一样用 script 标签引入

    <!DOCTYPE html>
    <html>
    <header>
        <meta charset="utf-8">
        <!-- 引入 ECharts 文件 -->
        <script src="echarts.min.js"></script>
    </header>
    </html>
				 
3.在绘图前我们需要为 ECharts 准备一个具备高宽的 DOM 容器。如下
 
    <body>
    <!-- 为 ECharts 准备一个具备大小（宽高）的 DOM -->
    <div id="main" style="width: 600px;height:400px;"></div>
    </body>

4.在js中基于准备好的dom通过 echarts.init 方法初始化一个 echarts 实例,并通过 setOption 方法生成一个图表

    <!DOCTYPE html>
    <html>
    <head>
        <meta charset="utf-8">
        <title>ECharts</title>
        <!-- 引入 echarts.js -->
        <script src="echarts.min.js"></script>
    </head>
    <body>
     </script>
        <!-- 为ECharts准备一个具备大小（宽高）的Dom -->
        <div id="main" style="width: 600px;height:400px;"></div>
        <script type="text/javascript">
        // 基于准备好的dom，初始化echarts实例
        var myChart = echarts.init(document.getElementById('main'));
        // 指定图表的配置项和数据
        var option = {
        };
        // 使用刚指定的配置项和数据显示图表。
        myChart.setOption(option);
    </script>
    </body>
    </html>

5.其中option
