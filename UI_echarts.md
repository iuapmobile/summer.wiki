## ECharts图表开发说明
### ECharts介绍
    本次开发依赖于第三方插件--ECharts（一个纯 Javascript 的图表库，可以流畅的运行在 PC 和移动设备上，兼容当前绝大部分浏览器    （IE8/9/10/11，Chrome，Firefox，Safari等），底层依赖轻量级的 Canvas 类库 ZRender，提供直观，生动，可交互，可高度个性化定制的数据可视 化图表。）
###具体使用方法
     1.获取ECharts，需要从官网下载[echart](http://echarts.baidu.com/download.html),其中有很多版本可以下载，有精简版本，通用版本，还可以根据自己的项目需求自定义选择，本次选择了一个精简版本（只包含基础图表）
     2.引入Echart，只需要像普通的 JavaScript 库一样用 script 标签引入
                   `<!DOCTYPE html>
                    <html>
                    <header>
                            <meta charset="utf-8">
                            <!-- 引入 ECharts 文件 -->
                            <script src="echarts.min.js"></script>
                     </header>
                     </html>`
   3.在绘图前我们需要为 ECharts 准备一个具备高宽的 DOM 容器。
                    ` <body>
                          <!-- 为 ECharts 准备一个具备大小（宽高）的 DOM -->
                          <div id="main" style="width: 600px;height:400px;"></div>
                    </body>`
  4.
