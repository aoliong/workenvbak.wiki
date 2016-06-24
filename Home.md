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

1. 安装i8kutils
    $ sudo apt-get install i8kutils

2. 修改两个文件：/etc/default/i8kbuttons和/etc/default/i8kmon，设置 ENABLED=1
    ENABLED=1

3. 启动i8k
    $ sudo i8kmon start
4. 