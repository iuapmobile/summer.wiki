## 打开studio在左侧列表中找到config.xml文件，双击打开，选择插件选项勾选cordova-plugin-x-toast文件，并在权限选项中选择相关权限。最后保存文件。
## 提示框
###summer框架中的提示框可以使用cordova插件(cordova-plugin-x-toast)，主要功能包含：    
####1、                  
    window.plugins.toast.hide(); //隐藏提示框
####2、
    window.plugins.toast.showWithOptions({  //显示提示框
	    message: "hello",     //提示内容
	    duration: "short", // 显示时间2000 ms 
	    position: "bottom", //显示位置
	    styling: {     //提示框的样式
	      opacity: 0.75, // 0.0 (transparent) to 1.0 (opaque). Default 0.8 
	      backgroundColor: '#FF0000', // make sure you use #RRGGBB. Default #333333 
	      textColor: '#FFFF00', // Ditto. Default #FFFFFF 
	      textSize: 20.5, // Default is approx. 13. 
	      cornerRadius: 16, // minimum is 0 (square). iOS default 20, Android default 100 
	      horizontalPadding: 20, // iOS default 16, Android default 50 
	      verticalPadding: 16 // iOS default 12, Android default 30 
	    }
    });


## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/cordovaTest/toast)

## [更多参见](https://www.npmjs.com/package/cordova-plugin-x-toast)