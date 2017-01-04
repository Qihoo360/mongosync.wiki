安装

1、获取源代码

   $ git clone https://github.com/jacketwoo/mongosync

2、编译。进入mongosync目录，执行make命令

   $ make

   编译完成后，$(MONGOSYNC_ROOT)/output目录下可以发现可执行文件（mongosync）以及配置文件（mongosync.conf）

3、清理

   $ make clean

说明：

   1、编译过程中，如果发现缺失依赖包，请根据说明安装相应依赖包

   2、请不要使用c++ 11编译

