  
# Google Cloud Platform 申请及设置  
  
参考资料：  
[免费申请谷歌云服务器](https://zhuanlan.zhihu.com/p/60993816) 申请部分不错。  
[GCP（Google Cloud Platform）入门](https://zhuanlan.zhihu.com/p/40983101) 设置很详细。  
  
资源：  
[美国相关信息生成](https://www.haoweichi.com/)  
[在线随机密码生成器](https://suijimimashengcheng.51240.com/)  
  
  
申请注意事项：  
- 需要外币信用卡。  
- 申请时，没有中国选项，可以选美国，利用资源生成相关信息，进行填写。  
- 正确填写信用卡信息。  
- 设置信用卡账单地址，可以选中国，进行设置。基本能够申请成功。  
- 登入后，会提示激活全部功能，不要激活，关闭即可。  
  
设置步骤：  
- 创建实例，选临近地区最小配置服务器，不用勾选容器选项，默认磁盘及系统映像，勾选两个允许HTTP HTTPS 流量。点击创建。完成。  
- 设置静态IP地址，打开 RPC-->外部地址 将临时改选成静态。确保IP地址不变。如果后续删除实例，需到此处删除相应的静态IP地址，释放资源，避免扣费。  
- 设置进站、出站防火墙规则，按教程即可。  
- 设置ssh登录。在实例界面点击ssh连接，选择“在浏览器窗口中打开”，执行`sudo passwd root` 设置root 密码。切换到root用户，编辑 `/etc/ssh/sshd_config` 设置如下：  
  
```  
PermitRootLogin yes  
PasswordAuthentication yes  
```  
  
即可用其他ssh工具进行登录。  
  
  
