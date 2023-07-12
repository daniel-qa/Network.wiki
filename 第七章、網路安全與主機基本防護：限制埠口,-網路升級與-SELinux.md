## 第七章、網路安全與主機基本防護：限制埠口, 網路升級與 SELinux [#](https://linux.vbird.org/linux_server/centos6/0210network-secure.php)



### 7.3 [限制連線埠口 (port)](https://linux.vbird.org/linux_server/centos6/0210network-secure.php#portlimit)

為什麼我們的主機會回應網路上面的一些要求封包呢？例如我們設定了一部 WWW 主機後，當有來自 Internet 的 WWW 要求時，我們的主機就會予以回應，這是**因為我們的主機有啟用了 WWW 的監聽埠口啊**！所以，**當我們啟用了一個 daemon 時，就可能會造成主機的埠口在進行監聽的動作，此時該 daemon 就是已經對網路上面提供服務了**！萬一這個 daemon 程式有漏洞，因為他提供了 Internet 的服務，所以就**容易被 Internet 上面的 cracker 所攻擊了**！所以說，仔細的檢查自己**系統上面的埠口到底開了多少個，並且予以嚴格的管理，才能夠降低被攻擊的可能性**啊！