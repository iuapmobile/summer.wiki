## 电池信息

####1、获取加速计                  
    function getMotion(){
        summer.getAcceleration(onSuccess);
    };
####2、传参来获取加速计 
    function watchMotion(){
        var options = { frequency: 1000 };  // Update every 3 seconds
        summer.watchAcceleration(options,onSuccess);
    }
### 成功回调
    function onSuccess(acceleration) {
        alert('Acceleration X: ' + acceleration.x + '\n' +
            'Acceleration Y: ' + acceleration.y + '\n' +
            'Acceleration Z: ' + acceleration.z + '\n' +
            'Timestamp: '      + acceleration.timestamp + '\n');
    }
### 失败回调
    function onError() {
        alert('onError!');
    }

## [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/cordovaTest/xMotion)

## [更多参见](https://www.npmjs.com/package/cordova-plugin-device-motion)