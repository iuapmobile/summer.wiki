## 电池信息

####1、电池电量变化信息                   
    summer.batterystatus(function(status){
        // status为返回电池信息，json格式。
        alert("Level: " + status.level + " isPlugged: " + status.isPlugged);
    });

## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/cordovaTest/xBatteryStatus)

## [更多参见](https://www.npmjs.com/package/cordova-plugin-battery-status)