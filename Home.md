spring aop 的重要概念：

连结点（joint point）  

切点（pointcut）可以看成连接点的集合

引入（introduction）

通知：（Advise）

切面（Aspect）可以看成 切点，引入，通知的集成体。
目标对象（target object）

Aop代理（proxy object）

织入（weaving）







Joinpoints: Points in a program's execution. For example, joinpoints could define calls to specific methods in a class
Pointcuts: Program constructs to designate joinpoints and collect specific context at those points
Advices: Code that runs upon meeting certain conditions. For example, an advice could log a message before executing a joinpoint

