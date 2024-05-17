# 應用層DNS介紹

![](https://github.com/daniel-qa/Network/blob/main/PIC4/DNS%E5%90%8D%E7%A8%B1%E8%A7%A3%E6%9E%90.png?raw=true)

* DNS 在 OSI 第七層

![](https://github.com/daniel-qa/Network/blob/main/PIC4/DNS%20%E5%9C%A8%20OSI%20%E7%AC%AC%E4%B8%83%E5%B1%A4.png?raw=true)

* DNS Server 範例

DNS 在最初的設計，是階層式的架構，就不用一台一台 DNS Server 去問

全世界每一家公司都有一台DNS，如果要一台一台問，就問不完了

![](https://github.com/daniel-qa/Network/blob/main/PIC4/DNS%20Server%20%E7%AF%84%E4%BE%8B.png?raw=true)

root 是固定的，只要找不到，就由 Root 往下一個一個問，只要找四台，就可以得到答案

asus 必須向 com 註冊，com 必須向 tw 註註，tw 必須向 root 註冊，每一層 DNS，都必須向它的上一層註冊，DNS 就是這種階層的架構

只要透過根，我只要問4台，全世界任何任何一台，一筆我都問的到

* ipconfig 查本機 DNS Server IP

![](https://github.com/daniel-qa/Network/blob/main/PIC4/ipconfig%20%E6%9F%A5%20DNS.png?raw=true)

168.95.1.1 這台是中華電信的 DNS Server

* DNS 名稱查詢過程
![](https://github.com/daniel-qa/Network/blob/main/PIC4/DNS%E5%90%8D%E7%A8%B1%E6%9F%A5%E8%A9%A2%E9%81%8E%E7%A8%8B.png?raw=true)

如果有查過的DNS，會記在 cache，如果查不到，會去找 hosts 檔，hosts 這個文字檔可以讓我們定義某一個名字 IP是多少

當1 和 2 都查不到，才會去查本機自定義的中華電信 DNS Server，中華電信的 DNS Server 會去查它自己的 Database，有沒有我要問的這一台，沒有的話，再去查它自己的 cache，有沒有曾經問過這一筆，再沒有的話，再去問根，一層一層問下來

* Host 檔名稱解析

![](https://github.com/daniel-qa/Network/blob/main/PIC4/Hosts%E6%AA%94%E5%90%8D%E7%A8%B1%E8%A7%A3%E6%9E%90.png?raw=true)

displaydns 這個指令，可以查詢本機的 cache

```
ipconfig /displaydns
```

![](https://github.com/daniel-qa/Network/blob/main/PIC4/displaydns%20%E6%9F%A5%E8%A9%A2%E7%B5%90%E6%9E%9C.png?raw=true)

* 用系統管理員的身分打開 notepad，修改 hosts 檔，加入 dns 對應

```
C:\Windows\System32\drivers\etc\hosts
```

![](https://github.com/daniel-qa/Network/blob/main/PIC4/%E4%BF%AE%E6%94%B9%20hosts%20%E6%AA%94.png?raw=true)

* Ping 新 DNS

![](https://github.com/daniel-qa/Network/blob/main/PIC4/ping%20%E6%96%B0DNS.png?raw=true)


* DNS 申請

https://www.namecheap.com/

![](https://github.com/daniel-qa/Network/blob/main/PIC4/namecheap%20%E7%94%B3%E8%AB%8BDNS.png?raw=true)

* namecheap DNS管理介面
![](https://github.com/daniel-qa/Network/blob/main/PIC4/namecheap%20DNS%E7%AE%A1%E7%90%86.png?raw=true)

* DNS Type

![](https://github.com/daniel-qa/Network/blob/main/PIC4/DNS%20Type.png?raw=true)

CNAME，別名

NS Record，Sub Domain ; 在公司太大時，分公司會用到

![](https://github.com/daniel-qa/Network/blob/main/PIC4/Sub%20Domain.png?raw=true)