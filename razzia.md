# razzia

# 1. 摘要

团建开场小游戏，热身游戏

# 2. 创建 .env 文件放在docker文件夹目录

值为：KEY=xxx

```
MANAGER_PASSWORD=xxx
```

# 3. Compose

```yaml
# 小游戏
services:
  razzia:
    image: ralex91/razzia:latest   
    container_name: razzia
    ports:
      - "3001:3000"
    volumes:
      - ./config:/app/config
    environment:
      - MANAGER_PASSWORD=${MANAGER_PASSWORD}   # 引用 .env 文件，避免密码硬编码
    restart: unless-stopped
    logging:                        # 日志轮转，防止磁盘被日志吃满
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    deploy:                         # 限制资源，防止单个容器拖垮宿主机
      resources:
        limits:
          memory: 512M
```



