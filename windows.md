# Windows	

# 1. 摘要

Docker部署的window，不能指望有太好的性能，主要看用于什么场景。

1）运维场景，需要安装特殊vpn，然后做远程运维的， 对跳板机要求不高。

2）挂机，安装一些小软件，如： 绿泡泡机器人 。



# 2. Compose

```yaml
services:
  windows:
    image: dockurr/windows
    container_name: windows
    environment:
      VERSION: "11l"          # 改成 LTSC，更轻、无商店应用
      LANGUAGE: "Chinese"
      RAM_SIZE: "6G"          # 保持不变，够应急用
      CPU_CORES: "4"          # 保持不变
      BALLOONING: "Y"         # 新增：空闲时把内存还给宿主机
      PROTECT: "Y"            # 新增：8006 网页加密码
      USERNAME: "登录账号"     # 建议放入 .env， 装之前定好，装完再改容易停在登录界面
      PASSWORD: "登录密码"      # 建议放入 .env
    devices:
      - /dev/kvm
      - /dev/net/tun
    cap_add:
      - NET_ADMIN
    ports:
      - "4000:8006"           # 保留你的端口映射
      - "43389:3389/tcp"      # RDP 日常用这个
      # - "43389:3389/udp"    # 建议注释掉：UDP 收益有限，少占一个映射
    volumes:
      - ./windows:/storage
      - ./shared:/shared
    restart: unless-stopped
    stop_grace_period: 2m
```

