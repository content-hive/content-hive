# 快速开始

**前置条件：** Docker

镜像发布在 GitHub Container Registry 和 Docker Hub。

```yaml
services:
  content-hive:
    image: ghcr.io/content-hive/content-hive:latest
    container_name: content-hive
    ports:
      - "6123:6123"
    volumes:
      - ./data:/config
    environment:
      - TZ=Asia/Shanghai
    restart: unless-stopped
```

保存为 `docker-compose.yml`，然后运行：

```bash
docker compose up -d
```

首次启动后，需要创建管理员账号：

```bash
BASE_URL="http://localhost:6123"

# 1. 检查是否需要初始化
curl -s "$BASE_URL/v1/system/health"
# data.setup_required: true

# 2. 创建管理员（自动登录，返回 token）
curl -s -X POST "$BASE_URL/v1/setup" \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "YourPassword123!"}'
```

密码要求：长度至少为 8 个字符，必须同时包含字母和数字。连续的相同字符不得超过两个，不能为常用的密码。可以添加更多字符和标点符号，让密码更加安全。

访问交互式 API 文档：`http://localhost:6123/docs`
