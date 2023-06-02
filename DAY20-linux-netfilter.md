DAY20

今天要來**介紹 linux 系統當中的 netfilter**，<br>
它在CentOS 7 之前都是預設的防火牆套件，在CentOS7之後就改由Firewalld 進行防護。
當然CentoS7 當中仍可將iptables裝回來，我們先不談及Firewalld的部分，<br>
因為 **netfilter的功能非常多，功用不僅限於防火牆而已**， <br>
**它甚至可以做NAT功能，甚至更多許多網路的服務(例如設備上接雙WAN的設定它都可以做到)，** <br>
在CentOS6上除了netfilter之外，還有一個防禦機制，它叫做 **SElinux (安全強化的linux)** <br>

它是由**美國國安局開放出來放置於其中，它專門針對程序、權限設定做限制，**<br>
所以我們在**系統上運作的服務，大多要取用系統資源時都得通過這一個關卡，** <br>
它的**設定方式是透過布林去進行的**。<br>
平常在測試機上面運作服務時，我捫會將SElinux關閉在進行，
因為很多時候會因為SElinux的運作造成我捫操作上的不便，
當然到了正式環境時會建議將其打開，
設定的地方在
```
#vim /etc/sysconfig/selinux //將其中enable 修改成disabled 後再重新開機就不會在啟用了。
```
若是希望現在就關閉它，可以使用指令
```
#setenforce 0
```
要啟用則是將0改成 1
然後再透過指令去確認它現在的運作狀況
```
#getenforce
```
關於SElinux操作大概先論述到這裡，<br>
來**進入今天的主題netfilter**