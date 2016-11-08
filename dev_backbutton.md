#监听返回键
    document.addEventListener("backbutton", onBackKeyDown, false);  //监听返回键
    function onBackKeyDown(){  
	    if(confirm("再点击一次退出!")){
	        summer.exitApp()
	    }; 
	    document.removeEventListener("backbutton", onBackKeyDown, false); //注销返回键  
        var intervalID = setInterval(function() {  
            clearInterval(intervalID);       
            document.addEventListener("backbutton", onBackKeyDown, false); // 监听返回键  
        }, 3000);
    };

解释：  
1、首先通过配置文件设置app以全屏显示  
2、$summer.fixStatusBar会调整header的pading-top为20，这样是为了header不至于和手机的statusbar重合。  
3、此时再通过$summer.offset($summer.byId('main')).h获取此时的offsetHeight就是最终frame要显示的区域。因为在fixStatusBar之前整个window的高度比非全屏要多20，而header没有多出20，所以导致的结果是main所在的区域比非全屏时要多20，所以frame的高度应该是在fixStatusBar之后的main区域的高度才对。  