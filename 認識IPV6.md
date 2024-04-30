# 認識IPV6

0 的部分，可以用::縮寫，省略

![](https://github.com/daniel-qa/Network/blob/main/PIC2/IPV6%20%E7%B8%AE%E5%AF%AB.png?raw=true)


* IPV6 的網段分配

![](https://github.com/daniel-qa/Network/blob/main/PIC2/IPV6%20%E7%B6%B2%E6%AE%B5%E5%88%86%E9%85%8D.png?raw=true)

<BR>

![](https://github.com/daniel-qa/Network/blob/main/PIC2/IPV6%20%E7%B6%B2%E6%AE%B5%E5%88%86%E9%85%8D2.png?raw=true)


前面的的四段，我們稱之為網段，後面這四段，我們稱之為主機

/64 是 subnet mask, 可以做細切，但是不需要，因為IP範圍夠大，每家公司有 2的16次方的網段可使用

假如主機全部是0，則代表這是一個網段

IPV6的網段，我們稱之為 Prefix, 0 可以省略不打

* IPV6 的動態 IP

IPV6 可以自動產生浮動IP，不需要 DHCP

SLAAC

有兩種方式，一種是隨機產生，一種是與網卡組合產生(SLAAC)

![](https://github.com/daniel-qa/Network/blob/main/PIC2/IPV6%20%E7%9A%84%20EUI-64%20for%20SLAAC.png?raw=true)


* IPV6 的公有與私有IP

![](https://github.com/daniel-qa/Network/blob/main/PIC2/IPV6%20%E5%85%AC%E6%9C%89%E5%92%8C%E7%A7%81%E6%9C%89IP.png?raw=true)

IPV6 第一碼，只要是 2 或 3，就是 Public IP

IPV6 前二碼，只要是FD，就是 Private IP

IPV6 最前面二碼，只要是 FF, 就是 Multicast 


FE80 相當於IPV4 的 169.254

169.254 是计算机网络中保留的用于链路本地地址的 IP 地址范围。当设备无法从 DHCP 服务器获取 IP 地址时，它们会自动分配给自己一个在此范围内的 IP 地址。这个范围通常用于设备需要在没有 DHCP 服务器的情况下在本地网络上相互通信的场景，比如点对点网络或网络设置和故障排除过程中。
