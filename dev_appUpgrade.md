# 应用外升级

## 一、注册应用商店，把安装包上传到应用商店。
+ **1.android把apk文件放到例如应用宝，小米应用商店，豌豆荚等应用商店，并填写版本名（appName），版本号（appCode）等信息，会得到下载地址（downloadUrl）。**
+ **2.ios要先申请开发者账号，获得向app store放安装包的权限，然后把ipa文件放到app store，并填写版本名（appName），版本号（appCode）等信息，会得到下载地址（downloadUrl）。**
+ **3.把版本名（appName），版本号（appCode），下载地址（downloadUrl）等信息写入数据库。**

## 二、检测app版本。
通过调取后台接口，会得到最新的版本号（appCode），再获取当前应用的版本号，进行比较。如果当前不是最前版本，可以得到下载地址（downloadUrl）。

## 三、升级安装。
如果当前不是最前版本，得到下载地址（downloadUrl），通过summer.openWebView()方法打开下载应用的网页（downloadUrl）进行下载并安装，安装完成后会自动替换原有的app文件。


