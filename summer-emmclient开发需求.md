
说明，原本的openWebApp（{appid}）换成openWin，目的壳自动打开 换成 js自行打开    



### 1、页面容器 2类     
1. （1）首页主容器 由一个固定tabbar和N个tabPage组成    
        tabbar提供背景（颜色或图片）、高度、由几个tabbarItem组成的定制能力    
        每一个tabbarItem可提供url、onclick能力      
1. （2）navigator页面容器    
        可定制左边子元素是icon、icon+text、text，每一个子元素的url或onclick    
        可定制右边有几个子元素组成，默认一个，每个子元素是icon还是text，每一个子元素的url或onclick    

1. （3）打开页面容器建议使用openWin，与原来openWin api保持一致，通过参数type来表达页面容器的类型    
    

### 2、提供可用于项目构建的studio工程
      最好以git的形式提供，方便提交更新      

     _下周二培训，开发_
               
### 3、MAM API
#### 3.1注册emm
    h5直接调用emm注册，注册成功后，向原生壳设置emm的地址、用户等信息
    
#### 3.2 MAM应用列表无需提供，h5直接调用emm服务获取
     
        getMAMAppList({    
            tenantid:"",    
            userCode:""    
        })    
     


#### 3.3 获取App本地已经安装的App列表，有新的子应用下载安装后需及时更新本地App列表
       
       getLocalInstalledAppList({
            //     
       })         
       返回值是一个json，其中app列表是Array，每一个Array元素是一个json，尽可能的返回更多的关于app的信息，例如appid、当前版本、存放位置、app首页地址、vercode、versionname、何时更新等

#### 3.4 下载自动安装
        第一次未下载时，通过调用installWebApp来下载安装。         
        下载中可以有js回调       
        下载完毕可以有js回调         
         
        installWebApp({    
            appid: 'xxx',      
            onProgress: function(){......},       
            onFinished: function(){......}           
        })       
            
    
### 3.5 如何打开应用中心的子app（下载后的）
        通过使用openWin的方式来打开首页，从而启动子app

###  3.6 如何升级子app
        通过升级子app服务来升级，升级中、升级完毕可定义js callback
        updateWebApp({
            appid: 'xxx',
            progress: function(){......},
            finished: function(){.....}
        })

### 3.7 如何删除子app
        removeWebApp({
            appid:’xxxx'
        })

 _下周二（2.28日完成）完成开发_


