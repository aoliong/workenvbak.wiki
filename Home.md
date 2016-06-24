# 工作环境恢复备份

目前主要使用Ubuntu 14.0, Dell inspiron 1464。

## 一，使用工具
### 1.控制风扇
最近天气非常火热，笔记本的风扇也经常罢工，导致温度上升，最终关机。
#### 1.1 监控风扇及其他部件的温度，使用psensor
    $ sudo apt-get install lm-sensors hddtemp psensor
    $ sudo hddtemp -d /dev/sda
    $ psensor 
[参考这里](https://linux.cn/article-2296-1.html)
    
#### 1.2 尝试控制风扇的转速

> 查看主板信息及服务信息等详细信息命令:
* $ sudo dmidecode |grep -A16 "System Information$"

1. i8kutils也无法控制风扇，使用i8kfan时，返回-1 0，估计系不支持这个类型的主板。

