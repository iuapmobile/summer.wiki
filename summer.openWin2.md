打开一个包含header+content+footer的window
### API
    summer.openWin({...})
### 示例代码2
       header+content+footer的方案：
    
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
        id: "theCollection",
        type: "collection",
        frames: frames,
    });
    
### 示例代码2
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
