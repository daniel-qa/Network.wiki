* Install iperf
```
sudo apt-get install iperf
```
* 在伺服器模式運行iperf
```
iperf -s
```

* 在另一個終端或主機上執行iperf測試（發送端）：
```
iperf -c <IP地址或域名>
```

* 測試持續時間：

預設情況下，iperf會持續測試**10秒**。你可以使用 -t 選項指定測試的持續時間，以秒為單位。

```
# 在客戶端模式運行iperf，持續測試20秒
iperf -c <伺服器IP地址> -t 20
```

* UDP測試：

預設情況下，iperf使用 **TCP**進行測試，但你也可以使用UDP進行測試。使用 -u 選項來指定UDP測試。

```
# 在客戶端模式運行iperf，連接到伺服器並進行UDP測試
iperf -c <伺服器IP地址> -u
```