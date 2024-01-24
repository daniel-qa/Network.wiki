# 什麼是 OSI 模型？

開放式系統互相連線 (OSI) 模型是由國際阻止為實現標準化而建立的一種概念模型，
它能使各種通訊系統使用標準[通訊協定](https://www.cloudflare.com/learning/network-layer/what-is-a-protocol/)進行通訊。通俗來說，OSI 為不同的電腦系統建立了一個能夠互相通訊的標準。

我們可以將 OSI 模型視為電腦網路的一種通用語言。它建立在將通訊系統拆分為七個抽象層這一概念的基礎之上，每一層都堆疊在最後一層之上。

OSI 模型的每一層均處理特定作業，並與其上下的層進行通訊。[DDoS 攻擊](https://www.cloudflare.com/learning/ddos/what-is-a-ddos-attack/)針對網路連線的特定層；[應用程式層攻擊](https://www.cloudflare.com/learning/ddos/application-layer-ddos-attack/)以[第 7 層](https://www.cloudflare.com/learning/ddos/what-is-layer-7/)為目標，而通訊協定層攻擊以第 3 層和第 4 層為目標。

* 為什麼 OSI 模型如此重要？

盡管現今的網際網路並未嚴格遵循 OSI 模型 (它更為緊密遵循較簡單的網際網路通訊協定套件)，但 OSI 模型在對網路問題進行疑難排解上仍舊極為實用。無論是某個使用者的膝上型電腦無法連線網際網路，還是數千名使用者的網站被關閉，OSI 模型都能協助分解故障並分離故障來源。如果能夠將問題縮小至該模型的一個特定層，便能避免許多不必要工作。