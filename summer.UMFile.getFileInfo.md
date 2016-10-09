# 获取文件信息的服务

### 语法
summer.UMFile.getFileInfo(filepath);

### 参数

#### filepath
文件全路径，如"xxx/xxx/file.txt" 
以下为常见场景
1. 下载完成之后获取下载的文件信息
2. 相机拍完之后，获取文件信息
3. 从相册获取之后，获取文件信息


### 示例：
summer.UMFile.getFileInfo("data/0/user/***.png");