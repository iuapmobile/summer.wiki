     $summer对象提供了对HTML DOM和常用js方法，不涉及任何原生服务的调用。这是有别于summer对象的（summer对象是一个提供所有原生服务的对象）    
* ### byId
    document.getElementById的简写

* ### attr
参数个数决定该方法是获取属性还是设置属性    
含义同element.getAttribute(name)的简写    
含义同element.setAttribute(name, value)的简写    
##### 语法    
    summer.attr(el, name)//获取el的name属性    
    或    
    summer.attr(el, name, value)//设置el的name属性值为value    

* ### hasCls
该element是否含有指定更多class    
含义同el.className.indexOf(cls)       
##### 语法    
    summer.hasCls(el, cls)//el是否含有cls的类名，有返回true，没有返回false    


* ### addEvt
含义同element.removeEventListener(name, fn, useCapture)的简写
##### 语法
    summer.addEvt(el, name, fn, useCapture)

* ### rmEvt
含义同element.removeEventListener(name, fn, useCapture)的简写
##### 语法
    summer.rmEvt(el, name, fn, useCapture)