打开一个原生定制化的window容器（header+content+footer）    
    
window可以有type属性，取值 frames，表示这是一个包含多个frame的win容器      
     
frame可以有type属性，取值 frameGroup，表示这是一个包含多个frame的组（这些frame是tabPage形式，同时只能显示一个）    
#### 语法：
    summer.openWin({...})    
    summer.openWin({
        id:"",    
        url:"",//可有，可无
        type:"frames",    
        frames:[{},{},{}]        
    })    
#### header+content+footer：
    （1）实现方案1：            
        不指定win的url，通过2个frame定位来达到三段式效果，    
        一个全屏的frame，一个content的frame，header和footer属于全屏frame的一部分，
        理由：header和footer合并，减少一个webview的数量   
    
    summer.openWin({
        id: "win0",
        type: "frames",//指定win的类型        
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

    
     
    （2）实现方案2：            
        不指定win的url，通过3个frame定位来达到上、中、下三段式效果，    
        理由：header和footer内容隔离，可以各自控制自己逻辑、被复用                 
    
    var frames = [{    
            id: "frame1",    
            url: "x1.html",//header    
            position: {    
                top: 0,    
                height: 44,    
                left: 0,    
                right: 0,    
            }                    
     }, {    
            id: "frame2",//content    
            url: "x2.html",    
            position: {    
                top: 44,    
                bottom: 49,                            
                left: 0,    
                right: 0,    
            }    
     }, {    
            id: "frame2",//footer        
            url: "x3.html",    
            position: {    
                bottom: 0,    
                height: 49,    
                left: 0,    
                right: 0,    
            }    
    }]    
     
    summer.openWin({
        id: "win0",
        type: "frames",//指定win的类型     
        frames: frames,
    });    
    还可以再运行态，设置当前win的frames中的frame隐藏/显示等 
    //设置当前win上的frame1隐藏   
    summmer.setFrameAttr({    
        "id" : "frame1",    
        "hide" : true
    })    
    
#### header+content+footer，其中content是一个frameGroup（tab容器）  
     frame可以有type属性frameGroup
     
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
        "type": "frameGroup",//指定一个frame是一个Group        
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
        id: "win0",    
        type: "frames",    
        frames: frames        
    });    
    