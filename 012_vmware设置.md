# 虚拟机相关  
---  
## 1 虚拟机开机看不到网卡  
- 修改 /etc/sysconfig/network-scripts/ifcfg-eth0 文件  
- ONBOOT=yes  
- 然后配置地址，重启。  
  
## 2 克隆虚拟机后，mac地址冲突  
- 在虚拟机的设置里，网络适配器---高级---MAC地址---生成，生成新的MAC地址。  
- 修改 /etc/sysconfig/network-scripts/ifcfg-eth0 文件，  
- HWADDR=新的MAC地址  
- #### 删除70-persistent-net.rules 文件，此文件重启自动生成。  
- #### rm /etc/udev/rules.d/70-persistent-net.rules  
- 重启，解决。  
  
## 3 自动更新时间  
为了解决虚拟机重新启动后，系统时间不正确，可以在 /etc/profile 文件后，加入  
  `sudo ntpdate ntp2.aliyun.com`  
    即可在登录终端的时候自动更新时间，（要求系统安装ntpdate）。  
  
  
  
[VMware虚拟机下三种网络介绍及配置](https://www.jianshu.com/p/bb02b16d99ec)  