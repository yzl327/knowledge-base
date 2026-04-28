# Docker 常用命令速查表

## 镜像管理

```bash
# 构建镜像
docker build -t myapp:v1 .

# 查看本地镜像
docker images

# 删除镜像
docker rmi myapp:v1
```

## 容器管理

```bash
# 运行容器
docker run -d -p 3000:3000 --name app myapp:v1

# 查看运行中的容器
docker ps

# 进入容器
docker exec -it app sh

# 查看日志
docker logs -f app

# 停止并删除
docker stop app && docker rm app
```

## Docker Compose

```yaml
version: '3.8'
services:
  app:
    build: .
    ports: ['3000:3000']
    depends_on: [db]
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: myapp
```

```bash
docker compose up -d      # 启动所有服务
docker compose down       # 停止并清理
docker compose logs -f    # 查看日志
```

## 常用清理

```bash
docker system prune -a    # 清理所有未使用资源
docker volume prune       # 清理未使用卷
```
