#ios全屏显示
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

解释：  
1、首先通过配置文件设置app以全屏显示  
2、$summer.fixIos7Bar会调整header的pading-top为20，这样是为了header不至于和手机的statusbar重合。  
3、此时再通过$summer.offset($summer.byId('main')).h获取此时的offsetHeight就是最终frame要显示的区域。因为在fixIos7Bar之前整个window的高度比非全屏要多20，而header没有多出20，所以导致的结果是main所在的区域比非全屏时要多20，所以frame的高度应该是在fixIos7Bar之后的main区域的高度才对。  
