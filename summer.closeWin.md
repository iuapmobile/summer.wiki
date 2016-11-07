关闭指定 window，无参数时候关闭当前 window。       
### 语法
closeWin({params})

### params
#### id:
* 类型：字符串
* 默认值：无
* 描述：window的id

#### animation：
* 类型：JSON 对象
* 默认值：无
* 描述：（可选项）动画参数，不传时使用默认动画，type：动画类型，subType：动画子类型。
* 注：关闭页面时的动画和打开页面时的动画相反。
    
#### 内部字段:
        
    {        
         type:"fade",               //动画类型（详见动画类型常量）    
         subType:"from_right",      //动画子类型（详见动画子类型常量）    
         duration:300               //动画过渡时间，默认300毫秒    
    }         
    
### 示例代码
    summer.closeWin({
        id: 'root'
    });
### 补充说明
无