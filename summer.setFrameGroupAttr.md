设置 frameGroup上的属性    
**注意：这里的属性是frameGroup本省的属性，而不是组内的单个frame的属性 **   

### 语法
setFrameGroupAttr({params})

### params
#### id：
* 类型：字符串
* 默认值：无
* 描述：frame 组的id

#### hidden：
* 类型：布尔
* 默认值：无
* 描述：（可选项）frame 组是否隐藏
    
#### index：
* 类型：整数
* 默认值：无
* 描述：（可选项）组内索引号为index的frame作为当前显示页面    
**当设置index属性时，等价于setFrameGroupIndex方法 ** 
    

#### position：
* 类型：JSON 对象
* 默认值：无
* 描述：（可选项）frame 组区域   
      
内部字段：     
     
     {      
        left:0,             //左上角x坐标      
        top:0,             //左上角y坐标     
        width:320,           //宽度，若传'auto'，frame组从x位置开始自动充满父页面宽度       
        height:240            //高度，若传'auto'，frame组从y位置开始自动充满父页面高度     
    }     
    
### 示例代码1    
    
    //设置整个frameGroup隐藏
    summer.setFrameGroupAttr({    
        id: 'group1',    
        hidden: true    
    });    
    

### 示例代码2    
    
    //设置frameGroup内某个frame作为当前显示页显示，可通过组上的index属性来控制    
    //等价于summer.setFrameGroupIndex(),index是frameGroup的一个属性而已
    summer.setFrameGroupAttr({    
        id: 'group1',    
        index: 2       
    });     
    
    
### 补充说明
无

### 可用性
iOS系统，Android系统    
可提供的1.0.0及更高版本