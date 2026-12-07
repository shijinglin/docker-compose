# notediscovery

# 1. 摘要

在线笔记，配合Obsidian的Webdav同步使用。

如果手机端也使用Webdav，会导致笔记中的图片“污染”手机相册，也会占用大量手机空间。

使用在线笔记，方便在没常用pc的时候，也方便管理。

客户端Obsidian可配合 [claudian](https://github.com/YishenTu/claudian) 插件实现ai搜索、笔记整理。



# 2. Compose

```yaml
version: '3.8'
services:
  notediscovery:
    image: ghcr.io/gamosoft/notediscovery:latest
    container_name: notediscovery
    ports:
      - "3000:8000"
    volumes:
      # 笔记存储目录（Webdav的目录）
      - /volume2/AI/Obsidian:/app/data
      # 可选：数据库存储目录（用于用户信息、设置等）
      - ./database:/app/database
    environment:
      # 可选：设置时区
      - TZ=Asia/Shanghai
      # 可选：设置应用访问的基础 URL（如果使用反向代理，建议设置）
      - BASE_URL=外网域名访问地址，如：bj.mydomain.com
    restart: unless-stopped
    # 可选：资源限制
    # deploy:
    #   resources:
    #     limits:
    #       cpus: '0.5'
    #       memory: 512M
```

# 3. 笔记同步方案

![image-20261207190350549](notediscovery/image-20261207190350549.png)
