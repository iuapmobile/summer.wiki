#### getSysInfo 
该方法可以获取当前设备及系统的一些基本信息

#### 示例代码：
    var info = summer.getSysInfo(json);
    if(info.systemType == "android"){
    

    }else if(info.systemType == "ios"){
    
    }
其中json的键包含了原生端返回的数据，原生端根据键，取到相应的数据在回调方法中返回，json的格式如下：   
      
    json = {
        systemType : "android", //"ios"|"android"
        systemVersion : 7, // ios--> 7    android-->21
        
        statusBarAppearance : true, //false,默认显示手机状态条
        statusBarHeight : 20, //手机状态条高度，手机不同导致height不同
        statusBarStyle : "light", //light|dark			
        
        fullScreen : false, //是否是全屏，默认不全屏
						
        pageParam : "", //字符串或json格式         例如:{param0:123,param1:"abc"},//前一页面传递的参数    
						
        screenWidth : "", //屏幕宽dp
        screenHeight : "", //屏幕高dp

        winId : "", //当前window的id     
        winWidth : "", //当前window的width     
        winHeight : "", //当前window的height      
				
        frameId : "", //当前frame的id    
        frameWidth : "", //当前frame的id       
        frameHeight : "", //当前frame的id     
    }