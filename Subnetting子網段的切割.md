# Subnetting子網段的切割

* 切四個網段，速度提升 4 倍

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E5%88%87%E5%89%B2%E5%AD%90%E7%B6%B2%E6%AE%B5.png?raw=true)


![](https://github.com/daniel-qa/Network/blob/main/PIC/%E5%88%87%E5%89%B2%E5%AD%90%E7%B6%B2%E6%AE%B52.png?raw=true)


* 要用2進位的觀念來思考; 透過左邊都是1，來把網段切出來，來判斷目的 IP 跟我是不是同一個網段

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E5%88%87%E5%89%B2%E5%AD%90%E7%B6%B2%E6%AE%B5-2%E9%80%B2%E4%BD%8DMASK.png?raw=true)


* 我買了一台 Router，四台 SWITCH 做4個網段的切割

C Class 的網路，切4個網段，每個網段分配64個IP (保留前面2個 bit 做網段判斷)

網段的開頭，為 64 的倍數

0 , 64 , 128 , 192

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E5%88%87%E5%89%B2%E5%AD%90%E7%B6%B2%E6%AE%B53.png?raw=true)

這裡的 submask 是前面三個 byte, 再加後面的2個 bit, 最後的6個 bit 才是位置

前面2個 bit,十進位值是 192 ( 128 + 64)

* 前面27個 bit 

255.255.255.224 也可用 /27 來表示，代表 27 個 1

![](https://github.com/daniel-qa/Network/blob/main/PIC/Subnetting%E5%AD%90%E7%B6%B2%E6%AE%B5%E7%9A%84%E5%88%87%E5%89%B2.png?raw=true)

3 個 1 可以切 8 段，每段有 32 個 IP，用32 的位數來計算

32,64,96,128,160,192,224

網段的IP愈少，則範圍愈小，可減少網段的廣播數量，提升傳輸速率

減少一個bit，網路傳輸速度增加一倍
