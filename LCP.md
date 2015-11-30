### 概述
LCP，Linux连接池，支持跨语言、多服务连接池服务，减少由频繁建立和释放连接带来的系统开销，提升服务响应速度

### 特性
 * 支持跨语言(C, C++, PHP, JAVA, ...)共享连接池
 * 支持多服务(Memcached, MySQL, Redis, Oracle, ...)建立连接池
 * 线程安全
 * 对应用层透明

### 工作原理图

![LCP工作原理图](http://static.oschina.net/uploads/space/2015/1024/184928_NVyg_2493661.jpg)

###环境要求：
 * X86架构CPU
 * LINUX内核版本>=2.6.18
 * 物理机或基于VMware、KVM、XEN的虚拟机

### 安装步骤
1. $ [下载源码包](https://github.com/zzgang/kconnp/releases)
1. $ cd 解压目录
1. $ ./configure
1. $ make 
1. $ make install

### 使用
#####命令：
kconnp (stats|reload|start|stop|restart)
* stats: 输出连接池统计信息
* reload: 重新加载配置文件
* start: 启动连接池服务
* stop: 关闭连接池服务
* restart: 重启连接池服务

#####配置文件：
######文件：
* 全局配置文件: /etc/kconnp.conf
* 白名单:/etc/iports.allow
* 黑名单:/etc/iports.deny
* 通信原语：/etc/primitives.deny (从版本1.1.0加入)

######说明：
* 黑名单优先级高于白名单
* 通信结束原语是配置客户端通知服务器端关闭连接的应用协议串，为了保持连接状态，会将此原语禁止发送。
* IP地址和端口号如果均为具体配置，那么基于该IP和端口号的连接将会预派生
* 如果该配置为具体配置且为有状态的连接，那么该连接最多使用一次后，将会关闭
* 统计信息每5秒更新一次

#####附录：
###### 通知关闭原语
* memcache "quit\r\n"
* redis "QUIT\r\n"

持续添加中...

**有任何问题请联系**：zzgang2008@foxmail.com