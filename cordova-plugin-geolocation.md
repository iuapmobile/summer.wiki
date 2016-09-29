## 打开studio在左侧列表中找到config.xml文件，双击打开，选择插件选项勾选cordova-plugin-geolocation文件，并在权限选项中选择相关权限。最后保存文件。
## 地理位置
###summer框架中的联系可以使用cordova插件(cordova-plugin-geolocation)，主要功能包含：    
####1、获取定位信息                   
    summer.getLocation(
	function successFn(position) { //成功回调函数
		alert(typeof position) //返回值类型为object，键值为coords和timestamp为时间戳
		alert(position.coords.latitude)  //经度值  
		alert(position.coords.longitude) //纬度值
		alert(position.coords.accuracy)  //精确度    
	},
	function onError(error) { //失败回调函数
		 alert('code: '    + error.code    + '\n' +'message: ' + error.message + '\n');
	})	

## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/cordovaTest/qGeolocation)

## [更多参见](https://www.npmjs.com/package/cordova-plugin-geolocation)