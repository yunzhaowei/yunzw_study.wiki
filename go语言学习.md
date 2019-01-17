参考网站：
http://www.runoob.com/go/go-tutorial.html


概述
go语言安装方式，1，可以直接下载源码解压，解压到哪都行，原则上解压到/user/local/下面。2.直接安装：golang；3.直接安装：gccgo-go 。以上3中方式都可以搭建go开发环境。

go有个三个环境变量比较重要GOPATH和GOROOT和PATH。
PATH变量我们需要把go所在的bin目录加进去，以便我们可以直接找到go命令的位置。如果我们直接使用绝对路径引用go的话，这个命令可以不配置。
GOROOT在程序运行中如果要加载系统包，这个命令充当系统包查找路径使用，但是我们不用关系，这是有go系统根据bin的位置通过相对路径方式的定位（因为源码包的问题和）自动填充GOROOT以便找到系统包。
GOPATH命令是需要我们配置成当前路径的，这个是为我们编程时引用我们的包找路径而提供的，必须要配置的。

再说3中安装方式：
源码安装，我们一般需要配置path变量，目的是找到go命令位置。配置GOPATH指向当前路径。GOROOT不用管。

编译go程序。
go build -o special_a_program_name
当然可以直接运行，好像是：
go run program.go


go程序的入口是main包，这和c的入口是main函数一个道理。


集成开发环境：https://sourceforge.net/projects/liteide/
解压到想要安装的位置，然后找到liteide\bin\liteide.exe，直接运行就可以了，当然可以创建一个快捷方式到桌面。


go的网络编程：https://blog.csdn.net/redenval/article/details/79911167

Golang构建HTTP服务（一）--- net/http库源码笔记:https://www.jianshu.com/p/be3d9cdc680b
Golang构建HTTP服务（二）--- Handler，ServeMux与中间件：https://www.jianshu.com/p/16210100d43d

