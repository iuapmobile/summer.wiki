## 微信支付流程

### 可参考下边网址进行开发  
https://open.weixin.qq.com/cgi-bin/showdocument?action=dir_list&t=resource/res_list&verify=1&id=open1419317780&token=&lang=zh_CN

### 微信支付APP开发文档


#### 步骤开发
1. 商户系统先调用该接口在微信支付服务后台生成预支付交易单，返回正确的（预支付交易）回话标识后再在APP里面调起支付。
https://pay.weixin.qq.com/wiki/doc/api/app/app.php?chapter=9_1
2. APP端调起支付的参数列表
https://pay.weixin.qq.com/wiki/doc/api/app/app.php?chapter=9_12&index=2
3. 调用wechat插件的方法


'''
var params = {
    partnerid: '10000100', // merchant id    微信支付分配的商户号
    prepayid: 'wx201411101639507cbf6ffd8b0779950874', // prepay id    微信返回的支付交易会话ID
    noncestr: '1add1a30ac87aa2db72f57a2375d8fec', // nonce   随机字符串，不长于32位。
    timestamp: '1439531364', // timestamp       						//参数规定   ：    https://pay.weixin.qq.com/wiki/doc/api/app/app.php?chapter=4_2
    sign: '0CB01533B8C1EF103065174F50BCA001', // signed string   签名，详见签名生成算法
};
 
Wechat.sendPaymentRequest(params, function () {
    alert("Success");
}, function (reason) {
    alert("Failed: " + reason);
});
'''