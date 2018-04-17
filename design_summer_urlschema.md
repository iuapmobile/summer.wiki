在config.xml中新增节点
# IOS设置
### ios新增如下节点
参考文档：    
[iOS 设置URL Scheme](https://blog.csdn.net/sevenquan/article/details/54342281)    
[深入浅出话iOS URL Scheme（一）理论篇](https://www.jianshu.com/p/d3185c70cc44)    
在config.xml中新增节点    

    <urlScheme>testapp</urlScheme>
    
`注意：urlSchema的值可以自定义，建议使用appid，以避免与其他app发生urlSchema冲突`   
        
    <queriesSchemes>wechat,qq</queriesSchemes>
    
`注意：本App可以打开的白名单App，即白名单中的应用可以被本应用打开，多个值用，隔开（仅IOS可用） ` 
    
  
### 安卓新增如下节点
在config.xml中新增节点    
     <androidScheme>summerdemo</androidScheme>：
    注意：在网页中打开Summer应用需要配置的androidScheme，主要此值必须全小写英文（仅Android可用）    
支持的调用方式：
网页中新增如下跳转协议：即androidScheme://evaluateJavaScript?parameters=
注意：parameters参数需要使用url编码
如参数：
{"function":"open()","frameId":"newHome","winId":"homePage","parameters":{"aa":"vv"}}
编码完成后是
%7B%22function%22:%22open()%22,%22frameId%22:%22newHome%22,%22winId%22:%22homePage%22,%22parameters%22:%7B%22aa%22:%22vv%22%7D%7D
则页面跳转写入如下代码即可实现跳转
androidScheme://evaluateJavaScript?parameters=%7B%22function%22:%22open()%22,%22frameId%22:%22newHome%22,%22winId%22:%22homePage%22,%22parameters%22:%7B%22aa%22:%22vv%22%7D%7D
参数说明：
function：打开app后调用的方法
frameId：打开app时打开的frameId
winId：打开app时，app的winId必须存在，如果不存在，则无法调用后续方法，只能打开App
parameters：function中传递的参数
注意：
1、androidScheme的值只能为小写的英文字母
2、打开app若要传递参数，需要保证对应的winId还活着 