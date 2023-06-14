
[NAT原理与NAT穿透](https://zhuanlan.zhihu.com/p/353838320)


基本型(透過 Router Table Mapping IP)的的NAT设备已经很少了。或许根本我们就没机会见到。




## NAPT(Network Address/Port Translators)：

其实这种才是我们常说的 NAT

NAPT的特点是在网关时，会使用网关的 IP，但端口会选择一个和临时会话对应的临时端口。如下图：

![](https://github.com/daniel-qa/Network/blob/main/PIC/NAPT(Network%20Address-Port%20Translators).png?raw=true)

在客户机时 192.168.0.8:4000——6.7.8.9:8000

在网关时 1.2.3.4:62000——6.7.8.9:8000

服务器C 6.7.8.9:8000

网关上建立保持了一个 **1.2.3.4:62000** 的会话，用于 **192.168.0.8:4000 与 6.7.8.9:8000**之间的通讯。

**对于 NAPT，又分了两个大的类型**，差别在于，**当两个内网用户同时与 8000** 端口通信的处理方式不同：

### Symmetric NAT型 (对称型)

![](https://github.com/daniel-qa/Network/blob/main/PIC/Symmetric%20NAT%E5%9E%8B%20(%E5%AF%B9%E7%A7%B0%E5%9E%8B).png?raw=true)

在客户机时 192.168.0.8:4000——6.7.8.9:8000 192.168.0.8:4000——6.7.8.10:8000

**在网关时，两个不同session但端口号不同**  **1.2.3.4:62000——6.7.8.9:8000** **1.2.3.4:62001——6.7.8.10:8000**

服务器C 6.7.8.9:8000

服务器 D 6.7.8.10:8000

这种形式会让很多p2p软件失灵。


### Cone NAT型（圆锥型）

![](https://github.com/daniel-qa/Network/blob/main/PIC/Cone%20NAT%E5%9E%8B%EF%BC%88%E5%9C%86%E9%94%A5%E5%9E%8B%EF%BC%89.png?raw=true)

在客户机时 192.168.0.8:4000——6.7.8.9:8000 192.168.0.8:4000——6.7.8.10:8000

**在网关时，两个不同session但端口号相同** **1.2.3.4:62000——6.7.8.9:8000** **1.2.3.4:62000——6.7.8.10:8000**

服务器C 6.7.8.9:8000

服务器D 6.7.8.10:8000

目前绝大多数属于这种。

**Cone NAT又分了3种类型：**