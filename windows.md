# Window 80端口被占用  
该进程是Http.sys。它是http API的驱动组件，Http栈服务器。如果该端口被Http.sys占用，说明一些正在使用http.sys的应用程序在运行。这就是阻止Apache运行的原因，因为Http.sys占用着80端口。我们提供了一种应用程序的机制来帮助控制端口共享，但是我需要调查导致你遇到这种困难的是什么特殊应用程序。如果你能提供给我们“netsh http show servicestate”这条命令的输出结果，我就能找出是哪个应用程序在使用Http.sys。

你可以按照下面步骤禁用http.sys：
  
1. net stop http  

2. Sc config http start= disabled  

于是运行net stop http  

按y 确定  

再运行 Sc config http start= disabled  