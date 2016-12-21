###1、定义数据结构
* 这里的数据结构可以使server端与app端之间的传递的数据对象。       
* 如server端传递的数据已经定义好（非此数据结构），可以在前端通过js方法转化为此数据结构即可。   
* 该数据数据仅仅为实现动态的一种定义实现，并不作为强制性的定义，开发者完全可以自行定义数据结构，但建议应和自己的render逻辑相匹配，方便render逻辑使用。   
* 是否作为动态render单据页面算法时的数据结构,可根据自己的render算法实际情况而定        
        例如，使用knockout进行数据绑定加载审批单数据时，可以根据该数据结构重新构建viewModel对象。     
        例如，使用dot等模板引擎时，可以直接根据该数据结构进行template的构建。      
    

审批单据数据结构（参考）如下：    
      
     
    {   
        header : [{    
            fieldName : "单据号",    
            fieldValue : "BX6225881011016846"    
        }, {        
                fieldName : "客户",    
                fieldValue : "第1钢厂"    
        }, {        
                fieldName : "日期",    
                fieldValue : "2016-08-21"    
        }],          
        lines : [{         
            lineName : "表体1详情",       
                rows : [[{    
                    fieldName : "费用名称", //描述    
                    fieldValue : "招待费"    
                }, {    
                    fieldName : "时间", //描述    
                    fieldValue : "2007-12-03"    
                }, {    
                    fieldName : "人数", //描述    
                    fieldValue : "12"        
                }], [{    
                    fieldName : "费用名称", //描述    
                    fieldValue : "交通费"    
		}, {    
                    fieldName : "时间", //描述    
                    fieldValue : "2007-12-03"    
		}, {    
                    fieldName : "人数", //描述    
                    fieldValue : "2"    
		}]]    
        }, {    
            lineName : "表体2详情",    
            rows : [[{    
                fieldName : "费用名称", //描述    
                fieldValue : "招待费"    
            }, {    
                fieldName : "时间", //描述    
                fieldValue : "2007-12-03"    
            }, {    
                fieldName : "人数", //描述    
                fieldValue : "12"    
            }], [{    
                fieldName : "费用名称", //描述    
                fieldValue : "招待费"    
            }, {    
                fieldName : "时间", //描述    
                fieldValue : "2007-12-03"    
            }, {    
                fieldName : "人数", //描述    
                fieldValue : "12"    
            }]]    
        }],    
        lister : {title:"制单人",name:"张三"},    
        approve : {    
            title : "审批意见",    
            options : [{    
                text : "通过",    
                value : "1"    
            }, {    
                text : "不通过",    
                value : "0"    
            }, {    
                text : "驳回",    
                value : "2"    
            }],    
            value : "1",    
            opinion : "同意!"    
        }    
    }       
         
###2、render UI
根据数据结构render审批页面。    
render的方式有很多种选择：    
使用MVVM框架进行数据绑定    
使用dot等模板引擎来render   
自定义for方法来实现html的     