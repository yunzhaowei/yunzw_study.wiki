概述
   debian系统的软件包流程和linux自动编译流程，这是两个概念。我经常搞混，搞不清，所以很难真正明白，总是一知半解。

   首先说自动编译吧，这个是根据autoscan、aclocal、autoconf、autoheader、automake、config等系列命令自动生成makefile和发布源码包等。也就是说，自动编译体系实现了源码的编译框架的自动构建自动发布功能，这里的发布都是tar.gz包。
   自动编译流程常用的2个流程如下图：
![流程1](http://dl2.iteye.com/upload/attachment/0024/9075/85397bd1-2737-3e73-8b17-a418f63dc87a.jpg)
![流程2](http://dl2.iteye.com/upload/attachment/0024/9079/4ce303cd-1133-31a8-aede-af9d1247ecd9.jpg)

   打包流程
   打包流程就是对源码打包，这个通过dh_*命令族解决。
   需要特别说明的是dh_*命令安装的核心文件是*.install(或者install)文件和*.dir（或者dir）这2个文件，*.install指定安装的动作，通常是要安装的文件或者目录，空格，目的位置，*.dir指定*.install中需要忽略的文件夹或路径。该两个文件有dh_install命令负责处理。同样debian目录下面的其他文件都几乎以后对应的命令处理。说明一下debian目录的产生执行dh_make就可以产生。在说明一下通过源码制作安装包时对源码目录和源码的tar文件的名字及格式有严格的要求，稍有不一致就会出错。

详细可以参考如下链接：https://blog.csdn.net/hmsiwtv/article/details/20298029
   


官方链接：
https://www.debian.org/doc/manuals/maint-guide/

工具命令：
检测软件包是否安装：aptitude show package 或者 dpkg -s package
