# 服务器搭建
## 1.注册[Google Cloud](https://console.cloud.google.com)
获取300美金体验
## 2.创建VM实例
自选规格
## 3.网络设置
1. VPC网络-外部IP地址-类型，将临时修改为静态（每个地区上限2个）
2. VPC网络-防火墙规则-创建，入站添加对应的TCP端口（包含面板65432及后续账号独立端口号）

# 服务端部署
## 1.安装[V2-UI](https://github.com/sprov065/v2-ui)
```
sudo -i
bash <(curl -Ls https://raw.githubusercontent.com/sprov065/v2-ui/master/v2-ui.sh)
```
## 2.登录面板
IP:65432@admin@admin
面板设置-修改账密
## 3.添加账号
注意：同步开放端口

# 客户端
## Windows
1. 下载[V2rayN](https://github.com/2dust/v2rayN/releases)
2. 导入URL，修改本地PAC
3. 启用HTTP代理，代理模式，自动启动

## Android
1. 下载[V2rayNG](https://github.com/2dust/v2rayNG/releases)
2. 导入地址
3. 启动

## iOS
1. 登录美区商店，下载i2Ray
2. 导入地址
