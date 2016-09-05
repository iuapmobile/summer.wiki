## 联系人
###summer框架中的联系可以使用cordova插件(cordova-plugin-contacts)，主要功能包含：    
1、查寻联系人                 
     <blockquote> summer.contacts.find(    
		{'filter':'海',    
		'multiple':true,    
		'hasPhoneNumber':true,    
		'desiredFields':[navigator.contacts.fieldType.name],    
		'fieldType':[navigator.contacts.fieldType.name]},    		
		function (contacts) {    
		     $alert(contacts);    
		     $alert(navigator.contacts.fieldType);    
		},    
		function (contactError) {    
		    alert('onError!');    
		}    
	) <blockquote>	 







## [用例github下载地址]()

## [更多参见](https://www.npmjs.com/package/cordova-plugin-contacts)