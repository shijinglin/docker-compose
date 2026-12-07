# 文字转语音、音色、本地模型

```yaml
services:
  voicestudio:
    image: palashdeb/omnivoice-studio:latest
    container_name: voicestudio
    ports:
      - "3010:3900"
    volumes:
      - ./data:/app/omnivoice_data
    environment:
      - TZ=Asia/Shanghai
      - OMNIVOICE_DATA_DIR=/app/omnivoice_data
      - HF_ENDPOINT=https://hf-mirror.com
      # key放.env 
      - OMNIVOICE_API_KEY=${key}
    restart: unless-stopped
```



