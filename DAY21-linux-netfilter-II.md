DAY21
今天要補充netfilter的其它操作<br>
昨天有說到netfilter它非常的強大，可以做到很多事情，我就先從(filter)連線這邊開始說起。

下面是為了簡單阻擋DDoS攻擊所修改出來的規則，這樣子限制無非是降低了伺服器的存取量，<br>
但也是為了保護伺服器不輕易被擊潰所做出的取捨調整，修改完後大家仍然是可以連接到TCP-80 以及 TCP -443，<br>
但會因為限制的關係，速度會相對的較為緩慢。

#80_Port可以有新連線，但有封包限制，當連線數超過100時，啟動每分鐘僅允許25個不連續的封包通過。
```
iptables -t filter -A INPUT -p tcp -m limit --limit 25/m --limit-burst 100 -m state --state NEW -m tcp --dport 80 -j ACCEPT
```
#443_Port可以有新連線，但有封包限制，當連線數超過100時，啟動每分鐘僅允許25個不連續的封包通過。
```
iptables -t filter -A INPUT -p tcp -m limit --limit 25/m --limit-burst 100 -m state --state NEW -m tcp --dport 443 -j ACCEPT
```