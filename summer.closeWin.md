# summer.closeWin
## 关闭 window

若当前正在进行 openWin、closeWin 等带动画过渡的 window 操作，调用此方法会失效

### 语法
closeWin()  
closeWin({params})

### params

#### id：  
类型：字符串  
默认值：无  
描述：（可选项）window的Id，不传时关闭当前 window，**当id为 root 时无效，即首页面window不允许关闭**。  

#### animation：
类型：JSON 对象  
默认值：无  
描述：（可选项）动画参数，不传时使用默认动画，type：动画类型，subType：动画子类型。  
内部字段：
{  
      type : "none",                //动画类型（详见动画类型常量）  
      subType : "from_left",       //动画子类型（详见动画子类型常量）  
      duration : 300                //动画过渡时间，默认300毫秒  
}  
  
### 示例代码

`//关闭当前window，使用默认动画`  
`api.closeWin();`  
  
`//关闭指定window，若待关闭的window不在最上面，则无动画     `
`api.closeWin({   `
     `id: 'page1'  `
 `});  `  

### 补充说明

无

### 可用性

iOS系统，Android系统

可提供的1.0.0及更高版本