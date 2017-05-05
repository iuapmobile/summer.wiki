# 应用外升级

## 一、注册应用商店，把安装包上传到应用商店。
+ **1.android把apk文件放到应用宝，小米应用商店，豌豆荚等应用商店，并填写版本名（appName），版本号（appCode）等信息，会得到下载地址（downloadUrl）。**
+ **2.ios把ipa文件放到app store，并填写版本名（appName），版本号（appCode）等信息，会得到下载地址（downloadUrl）。**
+ **3.把版本名（appName），版本号（appCode），下载地址（downloadUrl）等信息写入数据库。**

## 二、检测app版本。
通过调取后台接口，会的最新的版本号（appCode），再获取当前应用的版本号，进行比较。如果当前不是最前版本，可以通过得到下载地址（downloadUrl）。

## 三、升级安装。
如果当前不是最前版本，可以通过得到下载地址（downloadUrl），通过summer.openWebView()方法打开下载应用的网页进行下载并安装，安装完成后会自动替换原来的app。


