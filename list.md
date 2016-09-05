# 多种方式创建动态列表
##### iUAP Mobile 是一个开源的移动开发平台，能够引用第三方框架。本文通过引用不同的框架和模板引擎，创建相同的动态列表，适用于不同的场景。
### 1.for循环
###### 用原生js或者使用jq辅助开发动态列表：
        $li=$('<li class="um-listview-row">' +
     	      '<a href="#" class="um-list-item um-swipe-action um-no-icon">' +
     	      '<div class="um-swipe-btns"> <span class="um-swipe-btn um-delete">删除</span> ' +
     	      '</div>' +
     	      ' <div class="um-list-item-media msg-info"> <img alt="" src="'+item.img+'" width=50>' +
     	      ' <span class="um-badge">'+item.msgNum+'</span> </div> ' +
     	      '<div class="um-list-item-inner"> <div class="um-list-item-body"> ' +
     	      '<h4 class="um-media-heading fb f16 um-text-overflow">'+item.sender+'</h4> ' +
     	      '<p class="um-gray f14 um-text-overflow">'+item.lastMsg+'</p> </div> ' +
     	      '<div class="pr10"> <span class="um-gray f12">'+item.lastTime+'</span> </div> ' +
     	      '</div> </a></li>');
for循环适用于demo开发，不适合大型程序；
### 2.artTemplate 模板引擎
artTemplate是新一代javascript模板引擎,它采用预编译方式让性能有了质的飞跃，并且充分利用javascript引擎特性，使得其性能无论在前端还是后端都有极其出色的表现。更多介绍请参考[artTemplate官网](http://www.jq22.com/jquery-info1097)
##### 使用方法：
###### 在你的HTML页面里使用<script>标签引用artTemplate模板引擎。
    <script type="text/javascript" src="js/artTemplate.js"></script>
###### 创建一个script标签标签的属性为'type=text/html'，并加上属性id，示例代码：
    <script id="list" type="text/html">
    	<div class="um-listview-wrap" id="listview">
    		<ul class="um-list um-no-active">
    			{{each list as value i}}
    			<li class="um-listview-row">
    				<a href="#" class="um-list-item um-swipe-action um-no-icon">
    					<div class="um-swipe-btns">
    						<span class="um-swipe-btn um-delete">删除</span>
    					</div>
    					<div class="um-list-item-media msg-info">
    						<img alt="" src="{{value.img}}" width=50>
    						<span class="um-badge">{{value.msgNum}}</span>
    					</div>
    					<div class="um-list-item-inner">
    						<div class="um-list-item-body">
    							<h4 class="um-media-heading fb f16 um-text-overflow">{{value.sender}}</h4>
    							<p class="um-gray f14 um-text-overflow">{{value.lastMsg}}</p>
    						</div>
    						<div class="pr10">
    							<span class="um-gray f12">{{value.lastTime}}</span>
    						</div>
    					</div>
    				</a>
    			</li>
    			{{/each}}
    		</ul>
    	</div>
    </script>
###### 创建完模板后在业务代码中将模板渲染到页面中，示例代码：
     var data={list:jsonArray};
     var html = template('list', data);
     $('.um-content').html(html);
### 3.doT 模板引擎
dot.js是一个模板框架，在web前端使用。doT.js特点是快，小，无依赖其他插件。更多请参考[doT 官网](http://olado.github.io/doT/index.html);
##### 使用方法：
###### 在你的HTML页面里使用<script>标签引用doT模板引擎。
    <script type="text/javascript" src="js/doT.js"></script>
###### 创建一个script标签标签的属性为'text/x-dot-template'，并加上属性id，示例代码：
    <script type="text/x-dot-template" id="list">
    	<div class="um-listview-wrap" id="listview">
    		<ul class="um-list um-no-active">
    			{{~it.list:value:index }}
    			<li class="um-listview-row">
    				<a href="#" class="um-list-item um-swipe-action um-no-icon">
    					<div class="um-swipe-btns">
    						<span class="um-swipe-btn um-delete">删除</span>
    					</div>
    					<div class="um-list-item-media msg-info">
    						<img alt="" src="{{=value.img}}" width=50>
    						<span class="um-badge" data-bind="text:msgNum,visible:msgNum>0">{{=value.msgNum}}</span>
    					</div>
    					<div class="um-list-item-inner">
    						<div class="um-list-item-body">
    							<h4 class="um-media-heading fb f16 um-text-overflow" data-bind="text:sender">{{=value.sender}}</h4>
    							<p class="um-gray f14 um-text-overflow" data-bind="text:lastMsg">{{=value.lastMsg}}</p>
    						</div>
    						<div class="pr10">
    							<span class="um-gray f12" data-bind="text:lastTime">{{=value.lastTime}}</span>
    						</div>
    					</div>
    				</a>
    			</li>
    			{{~}}
    		</ul>
    	</div>
    </script>
###### 创建完模板后在业务代码中将模板渲染到页面中，示例代码：
    var data={list:jsonArray};
    var evalText = doT.template($("#list").text());
    $("#main").html(evalText(data));
