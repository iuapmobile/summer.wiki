打开一个包含header+content+footer的window
### openWin
    summer.openWin({...})
#### 示例代码1
    1. header+content+footer的方案：    
    开发者实现：将header和footer合起来使用一个全屏的frame实现，以减少webview的数量   
     
     
    summer.openWin({
        id: "win0",
        type: "frames",
        frames: [{    
            id: "frame0",    
            url: "frame0.html",    
            position: {    
                top: 0,    
                bottom: 0,    
                left: 0,    
                right: 0,    
            }                    
        },{    
            id: "frame1",    
            url: "frame1.html",    
            position: {    
            top: 44,    
            bottom: 49,                            
            left: 0,    
            right: 0,    
        }]
    });
     
    还可以再运行态，设置当前win的frames中的frame隐藏/显示等 
    //设置当前win上的frame1隐藏   
    summmer.setFrameAttr({    
        "id" : "frame1",    
        "hide" : true
    })    

### 示例代码2
       header+content+footer的方案：    
       开发者将header和footer各用一个指定位置的frame里，将header和footer内容隔离    
    
    var frames = [{    
            id: "header",    
            url: "1.html",    
            position: {    
                top: 0,    
                height: 44,    
                left: 0,    
                right: 0,    
            }                    
     }, {    
            id: "content",    
            url: "2.html",    
            position: {    
                top: 44,    
                bottom: 49,                            
                left: 0,    
                right: 0,    
            }    
     }, {    
            id: "footer",    
            url: "3.html",    
            position: {    
                bottom: 0,    
                height: 49,    
                left: 0,    
                right: 0,    
            }    
    }]    
     
    summer.openWin({
        id: "win0",
        type: "frameGroup",
        frames: frames,
    });    
    还可以再运行态，设置当前win的frames中的frame隐藏/显示等 
    //设置当前win上的frame1隐藏   
    summmer.setFrameAttr({    
        "id" : "frame1",    
        "hide" : true
    })    
    
### 示例代码3
       header+content+footer，其中content是一个frameGroup
    
    var frames = [{    
        "id": "header",    
        "url": "1.html",   
        "position": {    
            "top": 0,    
            "height": 44,    
            "left": 0,    
            "right": 0      
        }                    
     }, {    
        "id": "content",    
        "type": "frameGroup",
        "position": {    
            "top": 44,    
            "bottom": 49,                            
            "left": 0,    
            "right": 0    
        },
        "index": 0,    
        "frames": [{    
            "id": "content_frame0",    
            "url": "frame0.html"    
        }, {    
            "id": "content_frame1",    
            "url": "frame1.html"        
        }, {    
            "id": "content_frame2",    
           "url": "frame2.html"      
        }],    
        "callback": function(ret){    
            var curIndex = ret.index;     
            var oldIndex = ret.prevIndex;     
            var fId = ret.frameId;    
        }  
    }, {    
        "id": "footer",    
        "url": "3.html",    
        "position": {    
            "bottom": 0,    
            "height": 49,    
            "left": 0,    
            "right": 0   
        }    
    }]     
     
    summer.openWin({
        id: "theCollection",
        type: "collection",
        frames: frames,
    });

### 示例代码4
    1. header+content+footer，其中content是一个frameGroup
    
    var frames = [{    
        "id": "frame0",    
        "url": "1.html",   
        "position": {    
            "top": 0,    
            "height": 0,    
            "left": 0,    
            "right": 0      
        }                    
     }, {    
        "id": "content_frame",    
        "type": "tabs",
        "position": {    
            "top": 44,    
            "bottom": 49,                            
            "left": 0,    
            "right": 0    
        },          
        "index": 0,    
        "frames": [{    
            "id": "content_frame0",    
            "url": "frame0.html"    
        }, {    
            "id": "content_frame1",    
            "url": "frame1.html"        
        }, {    
            "id": "content_frame2",    
           "url": "frame2.html"      
        }],    
        "callback": function(ret){    
            var curIndex = ret.index;     
            var oldIndex = ret.prevIndex;     
            var fId = ret.frameId;    
        }  
    }];     
     
    summer.openWin({
        id: "win0",
        type: "frames",
        frames: frames,
    });
