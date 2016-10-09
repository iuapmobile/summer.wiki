# 上传文件

### 语法
summer.upload(json,sFn,eFn,headers);

### 参数
#### json 
###### fileURL:
需要上传的文件路径地址（本机路径，常见情景为拍照和相册返回的路径）

###### type：
上传文件的类型  > 例：图片为"image/jpeg"

###### params：
上传参数

###### SERVER：
服务器地址


#### sFn
成功的回调函数

#### eFn
失败的回调函数

#### headers
* 类型：JSON 对象
* 默认值：无
* 描述：（可选项）请求头


### 注意事项：
必须先选择cordova-plugin-file-transfer插件
### 示例：
summer.upload({
    fileURL : "",
    type : "image/jpeg",
    params : "{}",
    SERVER : "http://***"
},function (ret){
    alert("成功"+ JSON.stringify(ret));
},function(err){
    alert("失败"+ JSON.stringify(err));
});