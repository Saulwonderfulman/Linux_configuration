# immich安装教程
mkdir ./immich-app

cd ./immich-app

docker compose up -d

局域网访问网址
http://IP地址:2283

# immich配置
1. 系统管理-设置-外部图库-监控图库，打开即可

2. 系统管理-用户-编辑，存储标签修改为ruttan，其他用户注册账号后更改自定义存储标签以及存储模板

3. 系统管理-设置-存储模板-启用存储模板，修改为{{y}}/{{MM}}/{{filename}}

4. App → 设置 → 网络设置 → 开启自动 URL 切换：

本地网络：使用当前连接

外部网络：填 http://<Tailscale IP>:2283

# immich升级维护

## 小版本升级
拉取镜像并重启

docker compose pull

docker compose up -d

## 大版本升级
编辑 .env，修改 IMMICH_VERSION=v3

拉取镜像并重启

docker compose pull

docker compose up -d








