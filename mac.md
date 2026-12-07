# MAC	

# 1. 摘要

纯属技术研究，利用环境测试一些功能。

# 2. Compose

```yaml
services:
  macos:
    image: dockurr/macos
    container_name: macos
    environment:
      VERSION: "14"           # 选 14 (Sonoma) 对硬件更友好
      RAM_SIZE: "6G"          
      CPU_CORES: "4"          
    devices:
      - /dev/kvm
      - /dev/net/tun
    cap_add:
      - NET_ADMIN
    ports:
      - "4001:8006"           # 网页控制台改为 4001
      - "45901:5900/tcp"      # VNC 端口改为 45901
    volumes:
      - ./macos:/storage      
    restart: unless-stopped   
    stop_grace_period: 2m
```

