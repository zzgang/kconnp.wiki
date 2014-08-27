### 概述
随着互联网应用的日益广泛，服务器处理的连接数逐渐增加，建立和释放连接带来的开销逐渐增大。因此基于LKM的方式开发本模块来减少由频繁建立和释放连接带来的开销,提高服务器的整体性能，该模块仅支持LINUX内核版本2.6.18或者更高的版本。

### 安装步骤
1. $git clone http://github.com/zzgang/kconnp.git
1. $cd kconnp
1. $./configure
1. $make 
1. $make install

### 使用
#####命令：
kconnp (stats|ldcfg|start|stop|restart)
* stats: 输出连接池统计信息
* ldcfg: 重新加载配置文件
* start: 启动连接池服务
* stop: 关闭连接池服务
* restart: 重启连接池服务

#####配置文件：
######文件：
* 全局配置: /etc/kconnp.conf
`# This is the kconnp global conf
# The ACL files are /etc/iports.allow and /etc/iports.deny

# Maximum number of connections allowed to start
max_connections 1000

# Maximum number of seconds which a idle connection wait timeout for.
connection_wait_timeout 30

# Maximum number of requests a connection serves
max_requests_per_connection 0

# Minimum number of connections which are kept spare for per iport
min_spare_connections_per_iport 10

# Maximum number of connections which are kept spare for per iport
max_spare_connections_per_iport 20`

* 白名单:/etc/iports.allow
* 黑名单:/etc/iports.deny

######说明：
* 黑名单优先级高于白名单
* IP地址和端口号如果均为具体配置，那么基于该IP和端口号的连接将会预派生
* 如果该配置为具体配置且为有状态的连接，那么该连接最多使用一次后，将会关闭


**有任何问题请联系**：zzgang2008@gmail.com