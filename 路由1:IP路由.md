# 路由1:IP路由

* 第三層加 IP, 第二層加 MAC

![](https://github.com/daniel-qa/Network/blob/main/PIC/OSI%E7%AC%AC%E4%B8%89%E5%B1%A4%E5%92%8C%E7%AC%AC%E4%BA%8C%E5%B1%A4.png?raw=true)


* Tracert www.hinet.net

```
每一個 Router 會測三次，並分別列出時間; 可以由時間判斷出網路慢是卡在哪個 Router

第一個耀點, 可以推測為 HiNet 的 VDSL

最後一個躍點，連接到中華電信的機房

```
![](https://github.com/daniel-qa/Network/blob/main/PIC/tracert%20%E8%BF%BD%E8%B9%A4.png?raw=true)


* ifconfig

![](https://github.com/daniel-qa/Network/blob/main/PIC/ifconfig.png?raw=true)

子網路遮罩為 255.255.255.0，則 192.168.1 開頭的 ip 為同一個網段，直接傳輸，不需經過 Router

開頭不同，則傳到 Router，就是預設閘道 192.168.1.1，但我要連的目的IP的 MAC,不是 IP，要用先 ARP廣播，去詢問 1.1 這個 IP 的 MAC 是多少

廣播只能廣播同一個網段的Router, 問到之後，再把1.1的MAC封裝到第二層的目的MAC，再透過網路線送出去

每一台 Router 都有路由表，可以查一下台 Router

![](https://github.com/daniel-qa/Network/blob/main/PIC/IP%E5%B0%81%E5%8C%85%E5%82%B3%E9%80%81.png?raw=true)

左邊的電腦，要傳到右下 5.100 的電腦，傳輸的過程，5.100 的IP都不會變，但每經過一個 Router，就會換一個新的目的 MAC

<br>

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E5%B0%81%E5%8C%85%E8%A1%A8%E9%A0%AD%E8%88%87%E8%B3%87%E6%96%99%E5%85%A7%E5%AE%B9.png?raw=true)