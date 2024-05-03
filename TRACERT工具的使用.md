# TRACERT工具的使用

* 第三層的表頭，封包來源IP，目的IP

![](https://github.com/daniel-qa/Network/blob/main/PIC3/Tracert%20%E5%B7%A5%E5%85%B7.png?raw=true)

* IP Header

![](https://github.com/daniel-qa/Network/blob/main/PIC3/Tracert%20%E5%B7%A5%E5%85%B7_IP_Header.png?raw=true)

* Windows TTL 預設是 128

![](https://github.com/daniel-qa/Network/blob/main/PIC3/Windows%20TTL.png?raw=true)

TTL 每經過一個Router，會減一，只要大於0，Router 都會幫它傳送，如果等於 0，則會把封包傳回去來源電腦，告訴它到不了。

* Tracert 命令

![](https://github.com/daniel-qa/Network/blob/main/PIC3/Tracert%20%E5%B7%A5%E5%85%B72.png?raw=true)