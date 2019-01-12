概述
   debian系统的软件包流程和linux自动编译流程，这是两个概念。我经常搞混，搞不清，所以很难真正明白，总是一知半解。

   首先说自动编译吧，这个是根据autoscan、aclocal、autoconf、autoheader、automake、config等系列命令自动生成makefile和发布源码包等。也就是说，自动编译体系实现了源码的编译框架的自动构建自动发布功能，这里的发布都是tar.gz包。
   自动编译流程常用的2个流程如下图：
![流程1](http://dl2.iteye.com/upload/attachment/0024/9075/85397bd1-2737-3e73-8b17-a418f63dc87a.jpg)
![流程2](http://dl2.iteye.com/upload/attachment/0024/9079/4ce303cd-1133-31a8-aede-af9d1247ecd9.jpg)

详细可以参考如下链接：https://blog.csdn.net/hmsiwtv/article/details/20298029
   


官方链接：
https://www.debian.org/doc/manuals/maint-guide/

工具命令：
检测软件包是否安装：aptitude show package 或者 dpkg -s package
