# homebox

# 1. **家庭物品管理系统**

个人、家用物资管理系统

# 2. 创建 .env 文件放在docker文件夹目录

值为：KEY=xxx

```
KEY=xxx
```

# 3. Compose

```yaml
services:
  homebox:
    # 家用物品管理，标签管理，物资管理
    image: ghcr.io/sysadminsmedia/homebox:latest
    container_name: homebox
    restart: unless-stopped
    environment:
      - HBOX_WEB_MAX_UPLOAD_SIZE=10
      - HBOX_OPTIONS_ALLOW_ANALYTICS=false
      # 生产环境建议修改为随机强字符串，用于 API Key 哈希
      - HBOX_AUTH_API_KEY_PEPPER=${KEY}
      # 第一个注册账号是管理员，注册后可关闭注册功能
      - HBOX_OPTIONS_ALLOW_REGISTRATION=true
    volumes:
      - ./homebox-data:/data
    ports:
      - "3012:7745"
```

