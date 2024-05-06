# 了解TCP與UDP

![](https://github.com/daniel-qa/Network/blob/main/PIC3/%E4%BA%86%E8%A7%A3TCP%E8%88%87UDP.png?raw=true)


* UPD(一)

![](https://github.com/daniel-qa/Network/blob/main/PIC3/UDP(%E4%B8%80).png?raw=true)

1. TCP 和 UDP 都有 Port,代表連特定應用程式(服務)

2. Multicast 或 Broadcast 這種一對多的傳輸，一定要用 UDP


![](https://github.com/daniel-qa/Network/blob/main/PIC3/UDP(%E4%BA%8C).png?raw=true)

- C:\Windows\System32\drivers\etc

![](https://github.com/daniel-qa/Network/blob/main/PIC3/Services%20Port%E6%AA%94.png?raw=true)


- demo 抓 DNS UDP 53 port 封包

![](https://github.com/daniel-qa/Network/blob/main/PIC3/demo%20%E6%8A%93%20DNS%20UDP%2053%20port%20%E5%B0%81%E5%8C%85.png?raw=true)


ipconfig /displaydns  : 訪問過什麼DNS，IP是多少; 有訪問過，就會存在電腦的cach，下次就不用再問 DNS 了

ipconfig /flushdns  : 把這台電腦訪問過的 DNS cach 清掉

先用 flush 把 dns cache 清掉，再觀察 ping hinet 的封包狀態


- Ping HiNet

![](https://github.com/daniel-qa/Network/blob/main/PIC3/Ping%20HiNet.png?raw=true)


- Wireshark-Protocol DNS 

![](https://github.com/daniel-qa/Network/blob/main/PIC3/Wireshark-Protocol%20DNS.png?raw=true)

![](https://github.com/daniel-qa/Network/blob/main/PIC3/demo%20%E6%8A%93%20DNS%20UDP%2053%20port%20%E5%B0%81%E5%8C%852.png?raw=true)


- DNS Query，A 代表查詢 www.hinet.net 的 IP 是多少

![](https://github.com/daniel-qa/Network/blob/main/PIC3/demo%20%E6%8A%93%20DNS%20UDP%2053%20port%20%E5%B0%81%E5%8C%853.png?raw=true)

- DNS response query, Answer 回傳多個 IP，代表 www.hinet 這個網站有多台電腦，一台死掉時，還有容錯的效果

  DNS 會從這麼多 IP 中, 隨機挑一個給你，還有平衡負載的效果

![](https://github.com/daniel-qa/Network/blob/main/PIC3/demo%20%E6%8A%93%20DNS%20UDP%2053%20port%20%E5%B0%81%E5%8C%854.png?raw=true)