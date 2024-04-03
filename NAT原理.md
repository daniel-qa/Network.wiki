# NAT原理

* 私有 IP

這三個範圍的網段，Internet 沒有用，任何人要用，都可以拿去用

ISP 的路由器，會擋掉私有 IP 的封包，不會傳到 Internet

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E7%A7%81%E6%9C%89IP.png?raw=true)

* NAT 架構圖

NAT，就是當封包要出去的時候，SRC IP 由 Private IP 換為 Public IP

當封包從外面回來的時候，SRC IP 由 Public IP 換為 Private IP

![](https://github.com/daniel-qa/Network/blob/main/PIC/NAT%20%E6%9E%B6%E6%A7%8B%E5%9C%96.png?raw=true)

一個 IP 有 0 ~ 65536 的 Port, 不同的使用者，用不同的 port

![](https://github.com/daniel-qa/Network/blob/main/PIC/NAT%20Port.png?raw=true)