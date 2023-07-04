### IP Route

* 執行 ip route 輸出範例: 
```
default via 192.168.0.254 dev enp3s0 proto dhcp src 192.168.0.212 metric 100
168.95.1.1 via 192.168.0.254 dev enp3s0 proto dhcp src 192.168.0.212 metric 100
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
192.168.0.0/24 dev enp3s0 proto kernel scope link src 192.168.0.212 metric 100
192.168.0.254 dev enp3s0 proto dhcp scope link src 192.168.0.212 metric 100
```

* 說明1:
```
default via 192.168.0.254 dev enp3s0 proto dhcp src 192.168.0.212 metric 100：
```
 代表 default route 是 192.168.0.254, 封包數據並經由network interface enp3s0 ，流向目標ip為 192.168.0.212

* 參數說明
```
dev：指定用于发送数据包的网络接口设备。
proto kernel：表示该路由是由内核生成的。
scope link：表示这是一个本地链路路由。
src：指定发送数据包时要使用的源IP地址。
linkdown：表示该接口当前处于禁用状态。
```