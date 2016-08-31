## ECharts图表开发说明
### ECharts介绍
   本次开发依赖于第三方插件--ECharts（一个纯 Javascript 的图表库，可以流畅的运行在 PC 和移动设备上，兼容当前绝大部分浏览器   （IE8/9/10/11，Chrome，Firefox，Safari等），底层依赖轻量级的 Canvas 类库 ZRender，提供直观，生动，可交互，可高度个性化定制的数据可视 化图表。）
###具体使用方法
<div class="login" >				 
						<p class="title tc  mb10 fb ">WISE</p> 
						<p class="user username f14">&nbsp;</p>	             		 
                             <div class="pr">
                             	<input type="text" class="form-control um-no-brs username" placeholder="用户名">
                             	<span class="um-input-clear wise wise-clear um-circle  f16"></span>
                             	 
                             </div>				                        
		                 <p class="user f14   userpassword">&nbsp;</p>
		                 <div class="pr">
		                 	<input type="password" class="form-control um-no-brs userpassword" placeholder="密码">
		             		<span class="um-input-clear wise wise-eyeoff um-circle eye"></span>
		                 </div>		             	
	                    <button class="um-btn mt40" onclick="login()">登  录</button>
	                    <p class="tr   f14 mt15"><a href="#">忘记密码？</a></p>   					              
				</div>				 
在绘图前我们需要为 ECharts 准备一个具备高宽的 DOM 容器。如下：
<body>
    <!-- 为 ECharts 准备一个具备大小（宽高）的 DOM -->
    <div id="main" style="width: 600px;height:400px;"></div>
</body>
