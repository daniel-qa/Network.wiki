## 網路封包剖析器 Wireshark

* 下載

https://www.wireshark.org/download.html


### 應用教學

https://www.readfog.com/a/1651887414906556416


1. 在Wireshark 的主界面，
 
  選擇菜單欄上 **Capture -> Option**，**勾選 WLAN 網卡**（這裏需要根據各自電腦網卡使用情況選擇，**簡單的辦法可以看使用的 IP 對應的網卡**）。

  點擊 Start。啓動抓包。

![](https://github.com/daniel-qa/Network/blob/main/PIC/Wireshark1.jpg?raw=true)

wireshark 啓動後，wireshark 處於**抓包狀態中**。


1、執行需要抓包的操作，如 ping www.baidu.com。

2、操作完成後相關數據包就抓取到了。爲避免其他無用的數據包影響分析，可以通過在過濾欄設置過濾條件進行數據包列表過濾，獲取結果如下。

說明：

**ip.addr == 119.75.217.26 and icmp** 

表示**只顯示 ICPM 協議且源主機 IP 或者目的主機 IP 爲 119.75.217.26 的數據包**。

![](https://github.com/daniel-qa/Network/blob/main/PIC/Wireshark2.jpg?raw=true)

### Wireshakr 抓包界面

說明：數據包列表區中不同的協議使用了不同的顏色區分。協議顏色標識定位在菜單欄 View 

![](https://github.com/daniel-qa/Network/blob/main/PIC/Wireshark3.jpg?raw=true)