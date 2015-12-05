### Introduction
Reduce system overload by creating common connection pool in linux kernel layer.

###Requirements：
 * X86 CPU
 * Linux kernel Version >= 2.6.18
 * Host OR VM (KVM,XEN,Vmware, etc)

### Installation
1. $ [download src package](https://github.com/zzgang/kconnp/releases)
1. $ cd kconnp
1. $ ./configure
1. $ make 
1. $ make install

### Usage
#####Commands
kconnp (-v|stats|ldcfg|start|stop|restart)
* -v: version info (Since 1.0.1)
* stats: output the statistics infomation
* reload: reload the cfgs
* start: start the service
* stop: shutdown the service
* restart: restart the service

#####Configuration 
######Files
* Global: /etc/kconnp.conf
* White list for ACL: /etc/iports.allow
* Black list for ACL: /etc/iports.deny
* Communication primitives: /etc/primitives.deny (Since v1.1.0)

######Explains
* The priority of black list is higher than white black list.
* The primitives list are denied by client to server, which is send from client to server to notify the server    closing the connection positivly.
* If the iport is specified，the connections will be pre-connected.
* If the connection is configured stateful (tag: (S))，each connection only be use one time before closing. 
* The statistics infomation is updated every 5 seconds.

#####Appendix
######Shutdown Primitives (Since v1.1.0)
* memcache "quit\r\r"
* redis "QUIT\r\n"

keep adding.

**E-Mail:**：zzgang2008@gmail.com