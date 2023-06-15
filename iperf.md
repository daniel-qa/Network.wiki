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