调整 frame 到前面      
当参数里没有to的时候，等价于setFrameGroupAttr方法中升至index为0的情况

### 语法
bringFrameToFront({params})

### params

#### from：
* 类型：字符串
* 默认值：无
* 描述：待调整显示顺序的 frame 名字
    
#### to：
* 类型：字符串
* 默认值：无
* 描述：（可选项）frame 名字，不传时调整 from 对应 frame 到最前面，否则调整 from 对应 frame 到此 frame 前面示例代码
    
### 示例代码
    //将id为page1的window调整设置到最前面显示出来    
    summer.bringFrameToFront({    
        from: 'page1',        
    });    

    //将id为page1的window调整设置到id为page2的window的前面，    
    //如果page2为调整前显示页，则调整后page1的window则显示出来    
    summer.bringFrameToFront({    
        from: 'page1',    
        to: 'page2'    
    });  
       
### 补充说明
调整 frame 到前面