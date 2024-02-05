# 取得公用IP的方式

* **host 指令**
```
host www.google.com
```
# 取得本機對外 IP 的方式

但是，有一些外部服務可以幫助你查詢你的網絡所使用的公用IP地址。你可以使用像 "WhatIsMyIP" 或 "MyIP.com" 這樣的網站，或者使用命令行工具（例如 curl 或 wget）向一個外部服務發送HTTP請求來查詢你的公用IP。

例如，在命令行上，你可以使用以下命令：
```
curl ifconfig.me
```
或者：
```
wget -qO- ifconfig.me
```
這將返回你的本機所使用的公用IP地址。請注意，這樣的服務通常會提供一個簡單的HTTP介面來返回你的公用IP地址，並且這個方法僅適用於具有Internet訪問權限的設備。