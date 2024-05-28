# Firewall介紹

![](https://github.com/daniel-qa/Network/blob/main/PIC5/Firewall.png?raw=true)


* Firewall 範例

假設 FW 是防火牆設備，我規劃3個介面，3個Port，對應到不同的網段，每個介面都會有一個編號;

etho0 這個介面, 我透過中華電信連到 Internet

eth1，這個介面，我連到公司DMZ的網段; 所以DMZ網段，就是公司機房的網段，會有 Web server, mail server, 或者 DNS Server 等等

eth2, 這個介面，我接到公司的內部網段，這個網段會有員工的電腦，Filer Server,或 Databases Server 等等，

因為這三個網段的互動會經過中間的防火牆，所以這個防火牆就可以控制哪一個網段和哪一個網段之間的流量，或允許通過或不允許通過

![](https://github.com/daniel-qa/Network/blob/main/PIC5/Firewall-%E7%A4%BA%E6%84%8F%E5%9C%96.png?raw=true)

* Linux iptalbe ACCEPT

雖然使用指令，但和圖介面的觀念是一樣的，

![](https://github.com/daniel-qa/Network/blob/main/PIC5/Firewall%20linux%20iptable.png?raw=true)

```
iptable -A FORWARD -i eth0 -o eth1 -j ACCEPT
```

-i : input

-o : output

從 eth0 這個介面，流到防火牆，再從 eth1 這個介面離開防火牆

也就是 Internet 的使用者，從防火牆連入公司 DMZ 的網段，我接受允許它可以連入

這樣 Internet 的使用者可以連到公司的 web, 看到公司的網頁，

Intertnet 可以寄信給公司的 mail server

和圖形介面的差別，我就可以用滑鼠來選，不用下指令


* Linux iptable Drop

```
iptable -A FORWARD -i eth1 -o eth2 -j DROP
```

這個流量由 eth1 進入防火牆，由 eth2 離開防火牆，也就是DMZ這個網段的電腦，透過這台防火牆，要連入內部網段的電腦，

當它經過防火牆，防火牆就會把它擋掉，拒絕通過，

那為什麼要擋掉? 因為這台 web 讓 Internet 可以連入，就有被攻破的風險，沒有沒有漏洞的軟體，只要這台web被發現漏洞，被駭客入侵，

假如防火牆沒有擋掉的話，駭客就可以用這台 WEB 當跳板，經過這台防火牆，連入公司內部的網段，這樣他就可以連到 Databases, File Server

或者員工的電腦來竊取資料，所以我們在建置一台防火牆之前，一定要對這些基本觀念很清楚

不然設定的規格就是有漏洞的規則

![](https://github.com/daniel-qa/Network/blob/main/PIC5/Firewall%20linux%20iptable%20Drop.png?raw=true)


* -i eth0 -o eth1, 基本上，我會接受 ( -j ACCEPT)

Internet 上的使用者，要連到 DMZ 的電腦，基面上我會接受

 ![](https://github.com/daniel-qa/Network/raw/main/PIC5/Firewall-%E7%A4%BA%E6%84%8F%E5%9C%96.png?raw=true)

假如要做到更細的話，我們就需要在這個條件上再加入額外的參數，比如加入 recent 這個參數就可以讓我們設定到最近的流量，


比如，很多人會問，我的防火牆到底要不要開放 ICMP 讓 Intertnet 可以 ping 的到
