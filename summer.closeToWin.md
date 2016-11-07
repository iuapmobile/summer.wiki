关闭到指定 window，最上面显示的 window 到指定 id 的 window 间的所有 window 都会被关闭。    
若当前正在进行 openWin、closeWin 等带动画过渡的 window 操作，调用此方法会失效。    
### 语法
closeToWin({params})

### params
#### id:
* 类型：字符串
* 默认值：无
* 描述：window的id

#### animation：
* 类型：JSON 对象
* 默认值：无
* 描述：（可选项）动画参数，不传时使用默认动画，type：动画类型，subType：动画子类型。
* 注：关闭页面时的动画时和打开页面时的动画相反。
    
#### 内部字段:
        
    {        
         type:"fade",               //动画类型（详见动画类型常量）    
         subType:"from_right",      //动画子类型（详见动画子类型常量）    
         duration:300               //动画过渡时间，默认300毫秒    
    }         
    
### 示例代码
    summer.closeToWin({
        id: 'root'
    });
### 补充说明
无