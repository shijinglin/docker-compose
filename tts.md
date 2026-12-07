# TTS

```yaml
services:
  angevoice:
    image: maxblack777/angevoice-cpu:latest
    container_name: tts
    restart: unless-stopped
    ports:
      - "3011:8000"
    environment:
      TZ: Asia/Shanghai
      ANGEVOICE_DEPLOYMENT_PROFILE: cpu
      KOKORO_DEVICE: cpu
      MOSS_EXECUTION_PROVIDER: cpu
      MOSS_CUDA_ENABLED: "false"
      ZIPVOICE_CUDA_ENABLED: "false"
      ANGEVOICE_ENABLED_MODELS: kokoro,moss,zipvoice
      ANGEVOICE_ADMIN_CREDENTIALS_FILE: /app/credentials/admin-credentials.json
      ANGEVOICE_CREDENTIALS_DIR: /app/credentials
      ANGEVOICE_API_KEY_FILE: /app/credentials/.angevoice-api-key
      ANGEVOICE_RUNTIME_CONFIG_FILE: /app/config/runtime-config.json
    volumes:
      - ./models:/app/models
      - ./credentials:/app/credentials
      #- ./prompts:/app/prompts
      #- ./outputs:/app/outputs
      - ./config:/app/config
      - ./logs:/app/logs
```

