## 修改配置
```
vi /etc/ssh/sshd_config
passwd root
```

## 重启服务
```
sudo -i
/etc/init.d/ssh restart
```

## 配置启用
元数据 - enable-oslogin	- TRUE