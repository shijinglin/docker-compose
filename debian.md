# debian	

# 1. 摘要

纯属技术研究，利用环境测试一些 国产软件的功能。

# 2. Compose

```yaml
services:
  webtop:
    image: linuxserver/webtop:debian-xfce # 使用加速地址
    container_name: debian
    environment:
      - PUID=1000
      - PGID=10
      - TZ=Asia/Shanghai
      - CUSTOM_USER=账号      # 建议放入 .env
      - PASSWORD=密码          # 建议放入 .env。 设置网页登录密码
      - LC_ALL=zh_CN.UTF-8     # 强制全局中文环境变量
    ports:
      - "4002:3000"       
    volumes:
      - ./webtop_config:/config
      - ./data:/data  
    shm_size: "1gb"   
    restart: unless-stopped
```

