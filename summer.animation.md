### 使用范围
openFrame     
openWindow     
openFrameGroup      
       
closeWin    
closeFrame    
closeToWin
 
#### animation：
类型：JSON 对象  
默认值：无  
描述：（可选项）动画参数，不传时使用默认动画movein，type：动画类型，subType：动画子类型。  
内部字段：
     
    {     
        type:"none",                //动画类型（详见动画类型常量）    
        subType:"from_right",       //动画子类型（详见动画子类型常量）    
        duration:300                //动画过渡时间，默认300毫秒    
    }      
    
##### 动画类型
打开 window 或打开 widget 时的动画类型，Android 部分动画不支持，字符串类型    
取值范围    
    
    none                //无动画效果    
    push   | pop        //新视图将旧视图推开     
    movein | moveout    //新视图移到旧视图上面    
    fade                //交叉淡化过渡（不支持过渡方向）    
    
  
        
    flip                //翻转效果    
    reveal              //将旧视图移开,显示下面的新视图      
    ripple              //滴水效果（不支持过渡方向）         
    curl                //向上翻一页        
    un_curl             //向下翻一页        
    suck                //收缩效果（不支持过渡方向）        
    cube                //立方体翻滚效果      
         
可用性      
  iOS系统，Android系统（flip，ripple，curl，un_curl，suck，cube 类型不支持）     

**flip，ripple，curl，un_curl，suck，cube 类型暂不支持**    
    
    
#####动画子类型    
动画子类型，字符串类型    
部分动画如 fade 可能没有过渡方向    
取值范围
        
    from_right        //从右边开始动画    
    from_left        //从左边开始动画    
    from_top        //从顶部开始动画    
    from_bottom        //从底部开始动画   
      
可用性    
iOS系统，Android系统（仅限于from_right，from_left）    