# 下载文件

### 语法
summer.download(json);

### 参数

#### json
###### url:
下载文件的url

###### locate:
下载后文件存放的路径

###### filename:
下载后重命名的文件名

###### override:
下载后是否覆盖同名文件(true和false)


###### callback:
下载完成之后的回调函数

### 示例：
     summer.download({
        "url" : "http://xxx/xxx/xxx.png",
        "locate" : "download/image",
        "filename" : "newfile.png",
        "override" : "true", 
        "callback" : "downloadCallBack()"
     })


