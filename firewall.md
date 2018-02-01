# 前言
最近工作需要跟firewall打交道，在这里写下自己的使用心得。

# firewall
firewall主要的特性有：
1.支持区域设置
2.运行时跟持久化的配置是分离的
3.能够动态管理

## iptables

![](https://www.frozentux.net/iptables-tutorial/images/tables_traverse.jpg)

不管是从内部端口或者从连接互联网的端口进入的数据包，都需要从上面这种图中流动的。

图中，上面小写的表示表名，小写表示链。

### 表
iptables 包含 5 张表（tables）:

1. raw：用于配置数据包，raw中的数据包不会被系统跟踪。
2. filter：是用于存放所有与防火墙相关操作的默认表。
3. nat用于网络地址转换（例如：端口转发）。
4. mangle：用于对特定数据包的修改（参考 损坏数据包）。
5. security：用于强制访问控制网络规则

> 大多数情况下都不会使用raw，mangle和security表，因此我们只需要关注filter跟nat表即可。

> 为什么起名为iptables呢？因为定义了很多个表。

### 链与规则

可以说表是组织链的一种方式，而链则是组织规则的一种方式。
规则则定义了一系列用来匹配数据包和匹配成功之后的动作。链则更像一种钩子或者事件，数据包在上图流动的某个时间点触发某条链的规则。

> 内置目标是 ACCEPT， DROP， QUEUE 和 RETURN，目标扩展是 REJECT and LOG

默认情况下，任何链中都没有规则。可以向链中添加自己想用的规则。链的默认规则通常设置为 ACCEPT，如果想确保任何包都不能通过规则集，那么可以重置为 DROP。默认的规则总是在一条链的最后生效，所以在默认规则生效前数据包需要通过所有存在的规则。

> 常见options的含义： append (-A) 、 delete (-D)、 insert (-I) 、replace (-R)

### 实例
了解了前面的概念之后，现在是时候动手实际操作一下了。

在通常的情况下，我们可以使用ping来测试网络的连通性。

比如：

```
c7@computer:~$ ping 127.0.0.1 -t 4
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.063 ms
64 bytes from 127.0.0.1: icmp_seq=2 ttl=64 time=0.055 ms

```
使用iptables加入规则：
```
 sudo iptables -A INPUT -s 127.0.0.1 -p icmp -j DROP
```
sudo表示使用超级管理员，-A表示append，加入一条规则，-s表示source为127.0.0.1.INPUT表示INPUT链，-p表示协议，-j表示目标为drop。

之后再ping一次，就会发现ping不通了。

删除这条规则：
```
sudo iptables -D INPUT -s 127.0.0.1 -p icmp -j DROP
```
很容易发现，只是将-A变成-D而已。

> 如果要禁止其他主机的ping，我们直接使用非操作即可，比如-s !127.0.0.1。

> NAT：网络地址转换，我们可以以任何來源地址把封包送出去﹐但只有正确的源地址，封包才可以回来。如果有多台不同主机通过一条线路上网﹐那么就需要NAT了。

（未完待续）



参考资料
> iptables wiki:https://wiki.archlinux.org/index.php/Iptables_(%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)
> iptables官网：http://www.netfilter.org/projects/iptables/index.html