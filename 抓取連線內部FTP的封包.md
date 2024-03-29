# 抓取連線內部FTP的封包

* 第2層表頭 ( DataLink Layer )

來源 MAC 是本機的 MAC

目的 MAC 是 FTP Server 的 MAC ; 由於是內網，屬於同一個網段，故不需經過 Router (的 MAC)

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E9%80%A3%E7%B7%9A%E5%85%A7%E9%83%A8FTP-%E7%AC%AC2%E5%B1%A4%E8%A1%A8%E9%A0%AD%E7%9A%84MAC.png?raw=true)

* 第3層表頭 ( Network Layer)

來源 IP 是本機的IP，目 IP是 FTP Server 的 IP

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E9%80%A3%E7%B7%9A%E5%85%A7%E9%83%A8FTP-%E7%AC%AC3%E5%B1%A4%E8%A1%A8%E9%A0%AD%E7%9A%84IP.png?raw=true)

* 第4層表頭 ( TRANSPORT Layer )

來源 Port 是本機的服務 port (命令提示終端)

目的 Port 是遠端的 FTP Server port (21)

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E9%80%A3%E7%B7%9A%E5%85%A7%E9%83%A8FTP-%E7%AC%AC4%E5%B1%A4%E8%A1%A8%E9%A0%AD%E7%9A%84Port.png?raw=true)

* 第567層表頭

輸入USER

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E9%80%A3%E7%B7%9A%E5%85%A7%E9%83%A8FTP-%E7%AC%AC567%E5%B1%A4%E8%A1%A8%E9%A0%AD.png?raw=true)
