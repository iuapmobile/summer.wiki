summer.upgrade({
						"url":jsonVersionInfoOfServer.url,
						"version":{
							versionCode:jsonVersionInfoOfServer.versionCode,
							versionName:jsonVersionInfoOfServer.versionName
						}		
					}, function(){
						alert("升级完毕，请重新进入页面");
					},function(){
						alert("升级过程失败");			
					});