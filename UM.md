  UM对象提供了常用UI组件，不涉及任何原生服务的调用。       
* alert   
警告框 
    用法：
    UM.alert({
        title: '您点击了警示框按钮',
        btnText: ["取消", "确定"],
        overlay: true,
        ok: function () {
            $this.parent().next().children('.form-control').val('已点击');
        }
    });  
* toast    
默认居中toast提示，2秒钟自动消失    
    用法：UM.toast("xxxx")
