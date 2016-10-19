### 1、标准API命名
    summer.xxx()


### 2、标准API参数命名
#### 多个参数的，使用json格式定义
    summer.xxx({...})

#### 多个参数的，有回调的，使用json格式定义

    summer.xxx({...
        param1:"",    
        param2:"",
        callback:""
    })
    

### 3、summer.xxx()调用方式
####调用UMServer的方法
    summer.callService("UMNetwork.isAvailable", {}, true);
####封装cordova的方法
    summer.callCordova('summer-plugin-core.XUpgrade', 'exitApp', json || {}, successFn, errFn);
