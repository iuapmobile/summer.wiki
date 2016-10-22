## summer.getLocation()
##### 获取位置信息
### 语法：
     summer.getLocation(successFn, errFn);
+ **successFn**:获取位置成功的回调，回调返回的值中包含位置信息；
+ **errFn**：获取位置失败的回调，回调返回失败的信息

### 示例代码：
      function onSuccess(position) {
            alert('Latitude: '          + position.coords.latitude          + '\n' +
                  'Longitude: '         + position.coords.longitude         + '\n' +
                  'Altitude: '          + position.coords.altitude          + '\n' +
                  'Accuracy: '          + position.coords.accuracy          + '\n' +
                  'Altitude Accuracy: ' + position.coords.altitudeAccuracy  + '\n' +
                  'Heading: '           + position.coords.heading           + '\n' +
                  'Speed: '             + position.coords.speed             + '\n' +
                  'Timestamp: '         + position.timestamp                + '\n');
        };
        function onError(error) {
            alert('code: '    + error.code    + '\n' +
                  'message: ' + error.message + '\n');
        }
        summer.getLocation(onSuccess, onError);
### [用例github下载地址](https://github.com/iuapmobile/summerTest/tree/master/xServiceTest/qDevice)
 