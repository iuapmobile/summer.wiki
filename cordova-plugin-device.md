## 设备信息
####1、获取加速计                  
    function openDevice(){
        var model = summer.model();
        var uuid = summer.uuid();
        var version = summer.version();
        var platform = summer.platform();
        var manufacturer = summer.manufacturer();
        var serial = summer.serial();
        alert("model:"+model + ",uuid:" +uuid +",version:"+version+",platform:"+platform+",manufacturer:"+manufacturer+",serial:"+serial);
    };

## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/cordovaTest/xDevice)

## [更多参见](https://www.npmjs.com/package/cordova-plugin-device)