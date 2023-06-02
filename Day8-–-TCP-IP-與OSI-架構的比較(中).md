Day8 – TCP/IP 與OSI 架構的比較(中)

![](https://github.com/daniel-qa/Network/blob/main/PIC/Day7%20%E2%80%93%20TCP-IP%20%E8%88%87OSI%20%E6%9E%B6%E6%A7%8B%E7%9A%84%E6%AF%94%E8%BC%83(%E4%B8%8A).png?raw=true)

我們接續昨天的主題，今天**我們要先來聊的是Layer 3 階層(Internet)**

到底他在做什麼 ?

**我們常常可以聽到 Router 路由，其實都是透過這邊去做到的**，因為在階層架構當中， <BR>
**這邊以上才是能夠知道IP是什麼的地方。**

 
大家最常看到IP的地方，應該就是下圖所示，或者是用command line叫出來的東西。

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E7%B6%B2%E8%B7%AF%20IP.png?raw=true)

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E7%B6%B2%E8%B7%AF%20IP2.png?raw=true)

IP 我們說簡單點就是給你的一個可以連上網路的位置，當你沒有IP你就不能上網。<BR>
對於使用者端他們知道這樣就夠了。

**若你是個網管，那你就得要知道僅有IP，是沒辦法上網的，**
你**還要設定Gateway(GW)，這個就是我們說的路由了，** <br>
**GW (預設閘道) = Default Route(預設路由)**
你想要連接到甚麼不知道怎麼去的地方，都得要透過他幫你做導引，
**那要怎麼判斷甚麼是不知道怎麼去?**
我們前幾天有稍微聊到網段的部分，若你是這個網段當中的某一個IP，
那你知道怎麼去的地方就是這個網段內的所有IP。

EX: **172.16.1.0 /24** 代表網段內可以用的IP位置由 **172.16.1.1 → 172.16.1.254**

而我的IP是 **172.16.1.191**，就**表示這個網段內不管是1 – 254 之間哪個IP位置** <br>
**我都知道怎麼去(當然前提是在哪個IP是有綁在設備的狀況下)**