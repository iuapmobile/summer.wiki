# 下载文件

### 语法
summer.download({...});

### 参数
#### url:
下载文件的url

#### locate:
下载后文件存放的路径

#### saveType:
可选参数，默认值为private, 下载后文件存放区域类型    
public,android写入SDCard路径下，ios写入系统相册内                 
private，文件放在app内部私有路径下        


#### filename:
下载后重命名的文件名

#### override:
下载后是否覆盖同名文件(true和false)

#### callback:
下载完成之后的回调函数    
#####   回调参数ret对象
    
    {    
        fileSize:0,                 //文件大小，数字类型    
        percent:0,                  //下载进度（0-100），数字类型    
        state:0,                    //下载状态（详见下载状态常量）    
        savePath:''                 //存储路径（字符串类型）    
    }    
    



### 示例：
     summer.download({
        "url" : "http://xxx/xxx/xxx.png",
        "locate" : "download/image",
        "filename" : "newfile.png",
        "override" : "true", 
        "callback" : "downloadCallBack()"
     })

     summer.download({
        "url" : "http://xxx/xxx/xxx.png",
        "locate" : "download/image",
        saveType: "public"
        "filename" : "newfile.png",
        "override" : "true", 
        "callback" : function(ret){    
            if(ret.state==0){    
                //下载完毕     
            }else if(ret.percent){     
                //        
            }    
        }    
     })    


