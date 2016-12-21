###1、定义数据结构
审批单据数据结构如下：
    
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