DAY9 - TCP/IP 與OSI 架構的比較(下)

![](https://github.com/daniel-qa/Network/blob/main/PIC/Day7%20%E2%80%93%20TCP-IP%20%E8%88%87OSI%20%E6%9E%B6%E6%A7%8B%E7%9A%84%E6%AF%94%E8%BC%83(%E4%B8%8A).png?raw=true)

我們接續昨天的主題，今天**我們要先來聊的是Layer 4 階層(transport)以上的階層**

**Layer 4 (Transport)** 可以看到圖上面有寫到 **TCP / UDP**
顧名思義，這邊就是**能夠了解這兩個protocol的地方**， <br>
那這兩個協定的詳細介紹我就不在多說明了。

我們要來聊聊的是最上面的 **application階層，** <br>
顧名思義這個階層就是談論到我們一般在使用的service部分，
我們可以看到階層架構圖的最上面，
**一些平常會使用的service都會在這邊**，**硬體裝置包括Firewall / IPS / IDS / Proxy在這**

這邊要先開始講解一下這些層及架構服務的運作方法，<br>
我們可以看到他是透過一個 U型的型態就行遶送，<br>
假設我們要存取WEB服務，<br>
**在架構裡面，他就會被拆解成這樣去看**: <br>

***
**Application :WEB (HTTP / HTTPS)**

**Transport: TCP – 80**

**Internet : IP位置多少**

**Network Access: 封包要如何傳送**
***

當我們要連結一個網站，後面的架構就是如此。<br>
那我們知道其大概的運作架構後來簡單看一下他的裝置有哪些，<br>
**Firewall 是最明顯的，** 

**現在市面上防火牆有許多不同的廠牌，但以階層來看就會發現大多分為兩種。**

**一、Layer 4 防火牆 (Transport)**

**二、Layer 7 防火牆 (Application)**

後面我們會介紹一些防火牆操作時，會看到他的內部結構，
這邊先了解一下，這兩個東西到底有甚麼差別?