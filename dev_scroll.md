##区分window和frame下滚动条出现情况。
首先我们要清楚，我们的平台在实现原生上拉和下拉事件是基于webview，这个webview相当于浏览器，例如当列表高度大于webview的高度时候，需要调用原生上拉和下拉事件的时候我们应该让webview出现滚动条，而不是用div来实现滚动条。
####1在window场景下列表出现的滚动条示例。
页面结构html，body，um-win的高度都是屏幕高度，其中um-win是弹性布局，它由um-header、um-content、um-footer组成。这3部分高度之和为屏幕高度。其中um-content这个类定义了 overflow: auto;overflow-x: hidden属性，当um-content的子元素高度大于它时候，会出现滚动条，这个滚动条是通过div来实现的。
![](http://123.103.9.204:8081/portal/upload/doc/20161222/20161222100147221.png)