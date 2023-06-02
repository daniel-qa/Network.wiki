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

有在運用 linux 系統的人對它一定不陌生，我捫**許多的存取限制，NAT功能大多都是由它達成的。**

在CentoOS6 當中要**啟用netfilter很簡單，可以將其當作一個服務來操作就好**
```
#service iptables start
#chkconfig iptables on
```
在CentOS7版，因為服務都被包進systemctl當中，所以都是透過它進行調整。
```
#systemctl start iptables
#systemctl enable iptables
```
**netfilter 的操作指令是 iptables**，它可以在我捫的CLI介面直接直行，程序會馬上被套用。<br>
但我捫大多時候是使用shellscript的方式去進行它，<br>
看你是要寫在iptables的設定當中，或者另外寫一個shell出來讓它開機時載入都可以。<br>
我們這邊拿個簡單的範例來說明iptables的防火牆功能。<br>
**第一件事要要記住，防火牆規則這種東西，是 first match，** <br>
**也就是說當它比對到相對應的規則後就會直接使用這個規則，不會在管後面到底有沒有甚麼限制。**

不管裡面有沒有東西，都先把這邊清空掉。 (關於三個表內容可以詳見鳥哥的操作)
```
#iptables -F -t filter
#iptables -t filter -X
#iptables -F -t mangle
#iptables -t mangle -X
#iptables -F -t nat
#iptables -t nat -X
```
**lo 通常視本機localhost，所以就直接開放**，如此在進行自我的時候比較不會有問題
```
#iptables -t filter -A INPUT -i lo -j ACCEPT
#iptables -t filter -A OUTPUT -o lo -j ACCEPT
```