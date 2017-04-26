    打开一个包含header+content+footer的window
### API
      
    
    var frames = [    
        {    
            id: "header",    
            url: "1.html",    
            position: {    
                top: 0,    
                height: 44,    
                left: 0,    
                right: 0,    
            }                    
        },     
        {    
            id: "content",    
            url: "2.html",    
            position: {    
                top: 44,    
                bottom: 49,                            
                left: 0,    
                right: 0,    
            }    
        },    
        {    
            id: "footer",    
            url: "3.html",    
            position: {    
                bottom: 0,    
                height: 49,    
                left: 0,    
                right: 0,    
            }    
        }    
    ]    
     
    summer.openWin({
        id: "theCollection",
        type: "collection",
        frames: frames,
    });
    
    
