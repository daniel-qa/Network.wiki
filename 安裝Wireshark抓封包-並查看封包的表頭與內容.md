# 安裝Wireshark抓封包 並查看封包的表頭與內容

* [抓取連線內部FTP的封包](https://github.com/daniel-qa/Network/wiki/%E6%8A%93%E5%8F%96%E9%80%A3%E7%B7%9A%E5%85%A7%E9%83%A8FTP%E7%9A%84%E5%B0%81%E5%8C%85)

***

![](https://github.com/daniel-qa/Network/raw/main/PIC/%E5%B0%81%E5%8C%85%E8%A1%A8%E9%A0%AD%E8%88%87%E8%B3%87%E6%96%99%E5%85%A7%E5%AE%B9.png?raw=true)



* Wireshark Capture Option

選擇抓取哪一張網卡

![](https://github.com/daniel-qa/Network/blob/main/PIC/Wireshare-Capture-Options.png?raw=true)

* 停止抓封包

![](https://github.com/daniel-qa/Network/blob/main/PIC/Wireshare-%E5%81%9C%E6%AD%A2%E6%8A%93%E5%B0%81%E5%8C%85.png?raw=true)

* 搜尋封包

搜尋 ftp, 可以看到 USER 和 PASS 的資訊

![](https://github.com/daniel-qa/Network/blob/main/PIC/Wireshare-%E6%90%9C%E5%B0%8B%E5%B0%81%E5%8C%85.png?raw=true)

* 顯示表頭

顯示2,3,4,567層的表頭，以及來源 MAC和目的 MAC

( FTP 是 567 層表頭)

* 第2層表頭

來源 MAC 是我的網卡的MAC，目的 MAC 是我的 Router 的 MAC，目的 IP 才是丟到 Internet 上的 FTP Server



![](https://github.com/daniel-qa/Network/blob/main/PIC/%E9%A1%AF%E7%A4%BA2,3,4,567%E5%B1%A4%E7%9A%84%E8%A1%A8%E9%A0%AD.png?raw=true)



* 第3層表頭

來源 IP 是本機的IP，目的IP是 FTP 的 IP

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E7%AC%AC3%E5%B1%A4%E8%A1%A8%E9%A0%AD.png?raw=true)

* 第4層表頭

來源 Port 是本機的服務 port (命令提示終端)

目的 Port 是遠端的 FTP port (21)
![](https://github.com/daniel-qa/Network/blob/main/PIC/%E7%AC%AC4%E5%B1%A4%E8%A1%A8%E9%A0%AD.png?raw=true)

* 第567層表頭

輸入USER

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E7%AC%AC567%E5%B1%A4%E8%A1%A8%E9%A0%AD-USER.png?raw=true)

需要PASS

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E7%AC%AC567%E5%B1%A4%E8%A1%A8%E9%A0%AD-%20Password%20required.png?raw=true)

輸入密碼

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E7%AC%AC567%E5%B1%A4%E8%A1%A8%E9%A0%AD-%20Password.png?raw=true)

登入失敗 503

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E7%AC%AC567%E5%B1%A4%E8%A1%A8%E9%A0%AD-%20Login%20incorrect.png?raw=true)
