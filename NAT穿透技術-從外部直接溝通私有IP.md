# NAT穿透技術 從外部直接溝通私有IP [#](https://www.netadmin.com.tw/netadmin/zh-tw/technology/9E69BC3BDD3E427C8D1DAF3272983130?page=3)


## IP位址的轉換過程

![](https://www.netadmin.com.tw/upload/news/NP141113000214111316185305.png)

* 內部與外部的IP位址對應

![](https://www.netadmin.com.tw/upload/news/NP141113000214111316190401.png)

一開始由內部主機發起，再經由中間的 Router，透過上面的 "NAT translation table" 或 "NAT Table，

轉為規劃好的外部 IP，再將封包傳給外部主機

外部主機收到封包後，會照封包上的來源位置(也就是轉換過的外部 IP)，再回傳到這個 IP 位置

Router 接到回傳後的封包，會參考 NAT table，取得內部IP，再將封包的目的位置改為取得的內部IP。

NAT技術會去更改網路封包中的內容，不過只會更改"來源端IP位址"和"目的端IP位址"，但網路封包中原本就會被修改的東西還是會被修改，如"TTL"（Time To Live）值。


## NAT穿透技術

NAT穿透技術，英文稱為 **NAT Traversal**，也可以簡稱為NAT-T。

有許多不同的NAT穿透技術，但很難說有任何一種NAT穿透技術可以用於所有的NAT網路環境，主要原因是**NAT並沒有被標準化**。

**大部分的NAT穿透技術需要有一個伺服器**，而這個伺服器擁有公開IP位址。至於這個伺服器需要做什麼，各種NAT穿透技術並不太相同，有些NAT技術非常仰賴這樣的伺服器，可能會讓它協助所有的資料通訊，有些則只是需要讓這些伺服器協助建立一開始的連線即可。
