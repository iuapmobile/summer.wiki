## 打开studio在左侧列表中找到config.xml文件，双击打开，选择插件选项勾选cordova-plugin-http文件，并在权限选项中选择相关权限。最后保存文件。
## 网络请求
###summer框架中的联系可以使用cordova插件(cordova-plugin-http)，主要功能包含：    
####1、get请求数据                   
    summer.get({"URL":url},	//url为string类型，可选参数为{ id: 12,message: "test"}, { Authorization: "OAuth2: token" }
	function(response) {
		 alert(JSON.parse(response.data)[0].text); 
		 alert(typeof response) //返回类型为object 键值包括'headers','status'返回状态,'data'未返回数据类型为string
		 alert(typeof response.data)		
	}, 
	function(response) {
		$alert(response.status); 
	}
    )
####2、post请求数据                   
    summer.post({"URL":url },	//url为string类型，可选参数为{ id: 12,message: "test"}, { Authorization: "OAuth2: token" }
	function(response) {
		 alert(JSON.parse(response.data)[0].text); 
		 alert(typeof response) //返回类型为object 键值包括'headers','status'返回状态,'data'未返回数据类型为string
		 alert(typeof response.data)		
	}, 
	function(response) {
		$alert(response.status); 
	}
    )
####3、ajax请求数据                   
    summer.ajax({"URL":url,"type":"get"},	//url为string类型,type为请求方式
	function(response) {
		 alert(JSON.parse(response.data)[0].text); 
		 alert(typeof response) //返回类型为object 键值包括'headers','status'返回状态,'data'未返回数据类型为string
		 alert(typeof response.data)		
	}, 
	function(response) {
		$alert(response.status); 
	}
    )


## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/cordovaTest/qHttp)

## [更多参见](https://www.npmjs.com/package/cordova-plugin-http)