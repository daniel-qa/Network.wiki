# 了解TCP與UDP（二）

- TCP 有一個檢查位元，來確保封包沒有被異動
- 傳送速度太快速，可以告訴對方傳慢一點

![](https://github.com/daniel-qa/Network/blob/main/PIC3/TCP%20%E7%9A%84%E7%89%B9%E6%80%A7.png?raw=true)

- 連線導向

  要先建立 TCP 連線，才會上面那些可以控制的功能

- Windows Size

Windows Size = 1 時，代表一次只傳一個封包

![](https://github.com/daniel-qa/Network/blob/main/PIC3/TCP%20%E7%9A%84%20Windows%20Size.png?raw=true)

當網路通暢時，設為1太沒效率，Windows Size 改設為3,一次傳3個封包，再回應一個 ACK

![](https://github.com/daniel-qa/Network/blob/main/PIC3/Windows%20Size%20%E7%82%BA3.png?raw=true)

- 在 Packet 5 有 lost 時，會再自動重傳一次，並回應 ACK 7

![](https://github.com/daniel-qa/Network/blob/main/PIC3/Windows%20size%203,%20lost.png?raw=true)

![](https://github.com/daniel-qa/Network/blob/main/PIC3/TCP%20%E9%80%A3%E7%B7%9A%E7%9A%84%E5%9C%96%E7%A4%BA.png?raw=true)

每一次的 TCP 連線，一定有來源 IP,來源 Port, 目的 IP,目的 Port

可以用 **netstat -n** 來查看目前電腦的 TCP 連線

![](https://github.com/daniel-qa/Network/blob/main/PIC3/netstat%20-n%20%E7%9A%84%E7%A4%BA%E7%AF%84.png?raw=true)

![](https://github.com/daniel-qa/Network/blob/main/PIC3/netstat%20-n%20%E7%9A%84%E7%A4%BA%E7%AF%842.png?raw=true)

因為連線已建立，可以用 netstat -n 查看所有連線，會看到連到 213，21 port 這台 FTP Server 的連線

![](https://github.com/daniel-qa/Network/blob/main/PIC3/netstat%20-n%20%E7%9A%84%E7%A4%BA%E7%AF%843.png?raw=true)
mo 
一條連線，一定會有來源IP，來源 Port; port 會使用 1024後的 random port; 目的 ip 212, 目是 port 21, 就是我要連它的 FTP

![](https://github.com/daniel-qa/Network/blob/main/PIC3/TCP%20%E9%80%A3%E7%B7%9A%EF%BC%8CRandom%20Port.png?raw=true)

假如有一個 Web Server 80 port, 有三個 Client 端來連線，  Random Port，是有可能重覆的

![](https://github.com/daniel-qa/Network/blob/main/PIC3/netstat%20-n%20%E7%9A%84%E7%A4%BA%E7%AF%844.png?raw=true)


- 一台電腦，開三個瀏覽器

![](https://github.com/daniel-qa/Network/blob/main/PIC3/netstat%20-n%20%E7%9A%84%E7%A4%BA%E7%AF%845.png?raw=true)

![](https://github.com/daniel-qa/Network/blob/main/PIC3/TCP%20%E9%80%A3%E7%B7%9A%EF%BC%8C%E4%B8%89%E5%90%91%E4%BA%A4%E6%8F%A1.png?raw=true)

- TCP 連線，SYN，SYN-ACK，ACK

透過這三個封包，協調好連線的設定條件，我們再開始連線

序號，回應序號，Windows szie

有3個步驟，3個封包 

![](https://github.com/daniel-qa/Network/blob/main/PIC3/TCP%20%E9%80%A3%E7%B7%9A%EF%BC%8CSYN.png?raw=true)

- TCP 中斷連線

傳輸完畢，要中斷連線，必須要先跟對方說，對方說OK，對方也跟我說要中斷連線，我回Ok, 才樣子雙方才會中斷連線

UPD不需要做這些動作，所以 UDP 傳輸速度比較快

![](https://github.com/daniel-qa/Network/blob/main/PIC3/TCP%E4%B8%AD%E6%96%B7%E9%80%A3%E7%B7%9A.png?raw=true)