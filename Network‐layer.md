# Network-layer

```
什麼是網路層？

網路到網路的連接使網際網路成爲可能。
「網路層」是互聯網通信過程的一部分，這是連接發生的地方，通過在不同網路之間來回發送資料包來進行通信。

```

在 7 層 [OSI 模型](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)（如下）中，網路層是第 3 層。

[網際網絡（IP）](https://www.cloudflare.com/learning/ddos/glossary/internet-protocol/)通訊協定是這一層使用的主要通訊協定之一，還有用於[路由](https://www.cloudflare.com/learning/network-layer/what-is-routing/)、測試和[加密](https://www.cloudflare.com/learning/ssl/what-is-encryption/)的其他幾個通訊協定。

假設 Bob 和 Alice 連線到同一個區域網路（LAN），Bob 要給 Alice 發一條消息。由於 Bob 和 Alice 在同一個網路中，他可以通過該網絡向她的電腦直接發送消息。

然而，如果 Alice 在幾英里外的**另一個區域網路中**，Bob 的消息將**必須附上地址並發送到 Alice 的網路，然後才能到達 Alice 的電腦**，**這是一個網路層過程**。
