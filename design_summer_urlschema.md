# 一、URL Schema
### 通用的URL Scheme协议格式：    
参考文档：    
[iOS 设置URL Scheme](https://blog.csdn.net/sevenquan/article/details/54342281)    
[深入浅出话iOS URL Scheme（一）理论篇](https://www.jianshu.com/p/d3185c70cc44)         
[IOS之URL Scheme的使用（可以在app之间调用传递数据）](https://blog.csdn.net/wbw1985/article/details/26264029)  
   先来个完整的URL Scheme协议格式：  
       
`xl://goods:8888/goodsDetail?goodsId=10011002`    
    
通过上面的路径 Scheme、Host、port、path、query全部包含，基本上平时使用路径就是这样子的。     
      
`xl`:    代表该Scheme 协议名称        
`8888`:  代表该路径的端口号     
`goods`: 代表Scheme作用于哪个地址域        
`goodsDetail`: 代表Scheme指定的页面        
`goodsId`:  代表传递的参数      
 注意：此时协议summer不支持！如有此种需求可使用summer的URL Scheme来实现      

### summer框架下的URL Scheme协议格式： 
    xxxapp://evaluateJavaScript?parameters=xxxxxxxxxxxxx 
    `注意：在网页中打开summer应用xxx, 约定此值必须全小写英文 `    
     
`xxxapp`: 开发者自己指定的Scheme协议名称，建议使用appid等有意义含义的名字，同时避免与其他app发生冲突            
`evaluateJavaScript`:  执行js逻辑。具体是什么js逻辑，由？后面的parameter来定义     

   
# 二、Summer Scheme IOS配置
### 在config.xml下新增如下节点         
    <urlScheme>myApp</urlScheme>
    
`注意：urlScheme是关键字，不允许修改！     
      urlSchema的值可以自定义，建议使用appid，以避免与其他app发生urlSchema冲突（仅IOS可用）`   
 
扩展知识：      
     
    <queriesSchemes>wechat,qq</queriesSchemes>
    
`注意：本App可以打开的白名单App，即白名单中的应用可以被本应用打开，多个值用，隔开（仅IOS可用） ` 
    
  
# 三、Summer Scheme Andriod配置
### 在config.xml中新增节点  
      
     <androidScheme>xxxapp</androidScheme>    
         
    `注意：androidScheme是关键字，不允许修改    
          xxxapp，是开发者自己指定的协议名，建议起一个有具体业务含义的名字，同时避免与手机其他app发生冲突，此值必须全小写英文（仅Android可用） `       

# Summer URLScheme的定义方式    
通常在网页的一个链接来实现跳转，形式如：
    
    xxxapp://evaluateJavaScript?parameters=xxxxxxxxxxxxx    
    
注意：parameters参数需要使用url编码    
如参数：     
    
    {"function":"open()","winId":"homePage","frameId":"newHome","parameters":{"aa":"vv"}}    
     
xxxxxxxxxxxxxx需要使用URIComponent编码完成后是     
    
 `%7B%22function%22:%22open()%22,%22winId%22:%22homePage%22,%22frameId%22:%22newHome%22,%22parameters%22:%7B%22aa%22:%22vv%22%7D%7D`
    
则页面跳转写入如下代码即可实现跳转    
    
    xxx://evaluateJavaScript?parameters=%7B%22function%22:%22open()%22,%22frameId%22:%22newHome%22,%22winId%22:%22homePage%22,%22parameters%22:%7B%22aa%22:%22vv%22%7D%7D
    
**参数说明：**     
function：打开app后调用的方法
winId：`可选参数`，如果不指定windId，则默认打开app的首页对应的Win
frameId：`可选参数`，打开app的某（window下）一个指定的frame，前提是必须有winId存在；      
         如果没有frameId参数则不会打开frame；    
         打开Frame时，如果该frame不存在，则会自动创建Frame并执行Frame正常的加载过程，类似summer.openFrame  
         打开Frame时，如果该frame已经存在，则仅仅会显示出来,类似summer.openFrame 
parameters：function中传递的参数
注意：     
1、androidScheme的值只能为小写的英文字母     
2、打开app若要传递参数，需要保证对应的winId还活着      

# 四、urlSchema的几种场景总结：
我们以要启动app，并打开一个指定页面后，指定一个叫myfunc的js方法为例，来加以说明：    
### （1）打开app的`首页`，并执行某一个指定的js方法         
因为每一个app的默认首页的winId是root，因此url后的parameter的值为：     
      
     
        {       
            "function":"myfunc()",        
            "parameters":{"aa":"vv", "mywinId":"aa", "myFrameId":"bb"}       
        }     
       
    或  

        { 
            "winId": "root",     
            "function": "myfunc()",     
            "parameters": {"aa":"vv"}    
        }     
          
### （2）打开app某一个`指定window`，并执行某一个指定的js方法    
    url后的parameter的值为：   
                 
        {    
            "function":"myfunc()",    
            "winId":"homePage",    
            "url":"aa/newHome.html",     
            "parameters":{"aa":"vv"}    
        }   
     
### （3）打开app某一个`指定frame`，并执行某一个指定的js方法    
url后的parameter的值为：
           
    
         {    
             "function":"myfunc()",    
             "winId":"homePage",       
             "frameId":"newHome", 
             "url":"aa/newHome.html",               
             "parameters":{"aa":"vv"}     
         }     
       
    