# 什麼是 OSI 模型？

開放式系統互相連線 (OSI) 模型是由國際阻止為實現標準化而建立的一種概念模型，
它能使各種通訊系統使用標準[通訊協定](https://www.cloudflare.com/learning/network-layer/what-is-a-protocol/)進行通訊。通俗來說，OSI 為不同的電腦系統建立了一個能夠互相通訊的標準。

我們可以將 OSI 模型視為電腦網路的一種通用語言。它建立在將通訊系統拆分為七個抽象層這一概念的基礎之上，每一層都堆疊在最後一層之上。

OSI 模型的每一層均處理特定作業，並與其上下的層進行通訊。[DDoS 攻擊](https://www.cloudflare.com/learning/ddos/what-is-a-ddos-attack/)針對網路連線的特定層；[應用程式層攻擊](https://www.cloudflare.com/learning/ddos/application-layer-ddos-attack/)以[第 7 層](https://www.cloudflare.com/learning/ddos/what-is-layer-7/)為目標，而通訊協定層攻擊以第 3 層和第 4 層為目標。

* 為什麼 OSI 模型如此重要？

盡管現今的網際網路並未嚴格遵循 OSI 模型 (它更為緊密遵循較簡單的網際網路通訊協定套件)，但 OSI 模型在對網路問題進行疑難排解上仍舊極為實用。無論是某個使用者的膝上型電腦無法連線網際網路，還是數千名使用者的網站被關閉，OSI 模型都能協助分解故障並分離故障來源。如果能夠將問題縮小至該模型的一個特定層，便能避免許多不必要工作。

# What are the 7 layers of the OSI Model?

OSI 模型的七個抽象層從頂部到底部可定義如下：

7. 應用程式層

![](https://cf-assets.www.cloudflare.com/slt3lc6tev37/2rcDKpr4WLqoyAZ7GDKkyJ/7cab96402de7ac5465b86e617da3da4e/osi_model_application_layer_7.png)

這是唯一一個直接與來自使用者的資料進行互動的層。軟體應用程式類似於網頁瀏覽器，電子郵件用戶端依靠此應用程式層初始化通訊。但應該明確的是，用戶端軟體應用程式不是應用程式層的一部分；相反，應用程式層負責通訊協定和資料操作，軟體依靠這些來為使用者呈現有意義的資料。

應用程式層通訊協定包括 [HTTP](https://www.cloudflare.com/learning/ddos/glossary/hypertext-transfer-protocol-http/) 及 [SMTP](https://www.cloudflare.com/learning/email-security/what-is-smtp/)（簡易郵件傳輸通訊協定是支援[電子郵件](https://www.cloudflare.com/learning/email-security/what-is-email/)通訊的通訊協定之一）。