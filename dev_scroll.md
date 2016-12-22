##区分window和frame下滚动条出现情况。
####1在window场景下列表出现的滚动条示例。
首先页面结构html，body，um-win的高度都是屏幕高度，其中um-win是弹性布局，它由um-header、um-content、um-footer组成。这3部分高度之和为屏幕高度。其中um-content这个类定义了 overflow: auto;overflow-x: hidden属性，当um-content的子元素高度大于它时候，会出现滚动条，这个滚动条是通过div来实现的。
![](html.png)