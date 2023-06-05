DAY - 22

今天要介紹的是**如何去安裝proxy server**

相信大家一定不會很陌生，在**正常架構之下我們會使用自己主機的IP位址去進行連線作業**，<BR>
而再**設定了proxy之後**，你的**連線資訊會變成是透過那台 proxy主機去進行連線**， <BR>
既然都可以連線，那 **proxy的用途是要做甚麼?** 可以帶來甚麼**效益?**

在下圖我們可以看到，

**一般上網的方式**如圖左，可能就接到 **switch 設備通過防火牆然後就連上網**了。

而 **proxy上網方式**則會是**在LAN端，多一台proxy的伺服器**，我們**透過那台proxy伺服器去連接到網站**。

架構：

![](https://github.com/daniel-qa/Network/blob/main/PIC/Proxy%E4%B8%8A%E7%B6%B2.png?raw=true)

一般上網運作模式

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E4%B8%80%E8%88%AC%E4%B8%8A%E7%B6%B2.png?raw=true)

透過prxoy 上網的運作模式：

![](https://github.com/daniel-qa/Network/blob/main/PIC/%E9%80%8F%E9%81%8Eprxoy%20%E4%B8%8A%E7%B6%B2%E7%9A%84%E9%81%8B%E4%BD%9C%E6%A8%A1%E5%BC%8F.png?raw=true)

為什麼要這樣做呢？這樣做的好處在哪裡。 <BR>
原來是**好在快取**，以及**可以對網站進行存取限制**。 <BR>
對於網管人員來說，**有些網站不希望讓使用者可以進行存取，** <BR>
這時候**若公司架構有將其網路連線導向 proxy **的話，也**可以在這邊做存取限制**。 <BR>
當然你有 **Layer7的防火牆**，當然**也可以做到很超層級的限制**。