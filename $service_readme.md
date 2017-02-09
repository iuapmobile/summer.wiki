##### 兼容API仅仅适合一些及个别情况开发
##### 兼容API仅仅是一种阶段性过渡开发中使用的情况，官方强烈建议使用summer API
首先是建立一个跳转的连接：

[说明文字](#jump)




###何为兼容API？
对于一些dsl开发者来说想转为summer开发者时，还想保留以前的API使用习惯，可以通过引入iuapmobile.frameworks.core.js来达到兼容dsl原生服务调用的方法。

###什么时候会使用兼容性API？
* 一般开发者无需关心兼容API，直接使用summer API进行编程（推荐方式）    
* 只有一些老的dsl工程想迁移成为summer工程，一些dsl开发人员想快速迁移到summer框架上进行开发    

###API重大调整
1. dsl中的$ctx在summer中不存在了，取而代之的是MVVM框中的Model，因此在summer中所有涉及$ctx的地方均无法使用。    
1. callback中使用$ctx的地方，summer中均可以通过args对象的不同键值来获取
1. 其他个别 API，具体参考兼容API文档

<span id="jump1">###跳转到这里sdafffffffffffffffffffffffffffffff</span>
<span id="jump2">###跳转到这里sdafffffffffffffffffffffffffffffff</span>
<span id="jump3">###跳转到这里sdafffffffffffffffffffffffffffffff</span>
<span id="jump4">###跳转到这里sdafffffffffffffffffffffffffffffff</span>