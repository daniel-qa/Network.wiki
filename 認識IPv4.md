# 認識IPv4

* IP 位置的結構

 mask 的目的，是為了判斷目的 IP 是不是和我同一個網段

 前三碼是網段，最後一個碼是主機

 當前三碼和我一樣，就是同一個網段，這個封包我就直接傳給他

 前三碼和不同，就是和我不同的網段，我就把封包丟到 Router,由 Router 幫我傳到不同的網段

 subnet mask (**SM**)，有下面三種表達形式

![](https://github.com/daniel-qa/Network/blob/main/PIC/IP%E4%BD%8D%E7%BD%AE%E7%9A%84%E7%B5%90%E6%A7%8B.png?raw=true)



* 怎麼找到 Router IP :  找到預設閘道

預設閘道，就是 Router 的 IP

 電腦會先去找 ARP 的 cach, 有沒有 1.1 的 MAC, 沒有的話，再發 ARP 廣播去問到 1.1 的 MAC，再封裝第二層，目的的 MAC

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E9%A0%90%E8%A8%AD%E9%96%98%E9%81%93.png?raw=true)


* 最常見的三種IP位址等級

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E6%9C%80%E5%B8%B8%E8%A6%8B%E7%9A%843%E7%A8%AEIP%E4%BD%8D%E5%9D%80%E7%AD%89%E7%B4%9A.png?raw=true)


* Multicast 定址廣播

它的目的地是傳給特定幾個人

![](https://github.com/daniel-qa/Network/blob/main/PIC/Multicast%20%E5%AE%9A%E5%9D%80%E5%BB%A3%E6%92%AD%EF%BC%8CClass%20D.png?raw=true)

OSPF 動態路由


* 特殊 IP

在一個網段中，第一個IP和最後一個IP不能使用

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E7%89%B9%E6%AE%8AIP.png?raw=true)

1.0 不是 IP, 它是代表一個網段，1.255 是這個網段的廣播封包

我如果傳給 1.255，則這個網段的所有電腦都會收到

封包目的為 **255.255.255.255** ， 則**現在網段的所有電腦都會收到**

如果目的是 3.255 ，則它會透過 Router 幫我送到 3 的網段，再幫我廣播出去