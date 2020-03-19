1. 下载 https://hub.docker.com/editions/community/docker-ce-desktop-windows
2. 确保win10开启Hyper-V,重启
3. win-账号-登录选项,设置密码
4. docker设置Shared Dirves
5. docker配置Daemon镜像
```
{
  "registry-mirrors": ["https://registry.docker-cn.com"],
  "insecure-registries": []
}
```
6. 升级docker