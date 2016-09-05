设置 frame 组内指定索引号的Frame为当前组的可见frame    
### 语法
setFrameGroupIndex({params})

#### params
    
#### id：
* 类型：字符串
* 默认值：无
* 描述：frame 组id
    
#### index：
* 类型：数字
* 默认值：无
* 描述：frame 索引
    
#### scroll：
* 类型：布尔
* 默认值：false
* 描述：（可选项）是否平滑滚动至目标窗口，即是否带有动画
    
#### reload：
* 类型：布尔
* 默认值：false
* 描述：（可选项）是否刷新 frame
    
示例代码    
    
    summer.setFrameGroupIndex({     
        id: 'group1',     
        index: 2,    
        scroll: true    
    });    
      
    
### 补充说明
无

### 可用性
iOS系统，Android系统    
可提供的1.0.0及更高版本