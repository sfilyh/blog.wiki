
# 腾讯云snat方式共享上网

安装环境情况，一共两台机器，网络情况如下：

主机：10.0.0.4  (有外网ip，可上网)

主机：10.0.0.5 （无外网ip，不可上网）


**将可上外网的机器10.0.0.4 作为网关**


1、在网关机器（10.0.0.4）上开启IP转发
```shell
sudo vim /etc/sysctl.conf

#修改为1
net.ipv4.ip_forward=1

#使配置生效
sudo sysctl -p /etc/sysctl.conf
```

2、在网关机器（10.0.0.4）配置iptables，设置snat规则
```shell
#安装iptables 
sudo apt-get install iptables

#添加snat规则
iptables -t nat -I POSTROUTING -s 10.0.0.0/16 -j SNAT --to-source  10.0.0.4

#10.0.0.0/16 为需要上网的网段
#10.0.0.4 为网关的本地ip
```

3、在网关机器（10.0.0.4），查看snat规则
```shell
#查看snat规则
sudo iptables -t nat -v -L -n --line-number

#如果需要删除规则，可使用如下命令
#sudo iptables -t nat -D POSTROUTING <num>
```

![image.png](https://cdn.nlark.com/yuque/0/2022/png/89430/1658243193235-7331623e-1cd1-4ac2-bd42-86009f5f1392.png#clientId=u390e8e17-c014-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=221&id=u8b0ce8ec&margin=%5Bobject%20Object%5D&name=image.png&originHeight=442&originWidth=1612&originalType=binary&ratio=1&rotation=0&showTitle=false&size=95835&status=done&style=none&taskId=uf4916008-2df9-40da-b026-8dcef139012&title=&width=806)

4、网关机器（10.0.0.4），持久化iptables规则
```shell
sudo apt install iptables-persistent
sudo netfilter-persistent  save
```


5、登陆腾讯云后台，添加两条私网路由
路径：私有网络->路由表

1、下一跳，云服务器的公网IP（有公网ip，优先使用公网ip上网），这一条必须添加，否则snat无效

2、下一跳，到网关地址（10.0.0.4），没有公网ip的，使用网关上网。

![image.png](https://cdn.nlark.com/yuque/0/2022/png/89430/1658240914967-eb1d2c22-16d5-4eeb-8688-c979e56ed955.png#clientId=u390e8e17-c014-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=312&id=ufadddc21&margin=%5Bobject%20Object%5D&name=image.png&originHeight=624&originWidth=1686&originalType=binary&ratio=1&rotation=0&showTitle=false&size=87955&status=done&style=none&taskId=uf0108d70-9e5a-4992-aa23-ba2a7f04358&title=&width=843)

6、只需配网关、私网路由既可，主机10.0.0.5无需做任何配置，既可连通网络。

![image.png](https://cdn.nlark.com/yuque/0/2022/png/89430/1658243776245-0d7cf535-01c6-46b4-aaa5-23c84abb4da8.png#clientId=u390e8e17-c014-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=241&id=u1b52b5d6&margin=%5Bobject%20Object%5D&name=image.png&originHeight=482&originWidth=1238&originalType=binary&ratio=1&rotation=0&showTitle=false&size=136707&status=done&style=none&taskId=ua363f78e-26a5-45fe-aeb3-5ddbd8ae889&title=&width=619)



