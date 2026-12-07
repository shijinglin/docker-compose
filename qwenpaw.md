# qwenpaw

# 1. 摘要

阿里小龙虾，它的前身叫CoPaw，后改名Qwenpaw。

同小龙虾、爱马仕，但是个人使用、比较下来，它更简单。

后台对的大模型都一样，功能差距也不大， 我选简单、稳定的。

可绑定微信、QQ、飞书、华为小艺等。

# 2. Compose

```yaml
version: '3.8'

services:
  qwenpaw:
    image: agentscope/qwenpaw:latest
    container_name: qwenpaw-agent
    pull_policy: always
    ports:
      - "3016:8088"
    environment:
      - QWENPAW_AUTH_ENABLED=true
      - QWENPAW_AUTH_USERNAME=账号   # 建议放入 .env
      - QWENPAW_AUTH_PASSWORD=密码   # 建议放入 .env
    volumes:
      - ./qwenpaw_data:/app/working
      - ./qwenpaw_secrets:/app/working.secret
      - /volume2/AI:/data
    restart: unless-stopped
```

