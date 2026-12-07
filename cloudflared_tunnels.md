# cloudflared->tunnels 网络穿透+固定域名



# 1. 注册账号，获取Token

https://dash.cloudflare.com/

![image-20261207091611777](cloudflared_tunnels/image-20261207091611777.png)

# 2. 创建 .env 文件放在docker文件夹目录

值为：Token=xxx

```tex
Token=ey....
```

# 3. Compose内容

```yaml
services:
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared_tunnels
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token ${Token}

```

# 4. 域名注册：略

![image-20261207091917693](cloudflared_tunnels/image-20261207091917693.png)