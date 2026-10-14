# tiles-proxy

nginx 切片缓存代理，针对天地图，Docker 一键启动。

## 使用

1. `cp .env.example .env`
2. 编辑 `.env`，把 `YOUR_TOKEN_HERE` 换成你的天地图 token
3. `docker compose up -d`

Docker Compose 自动读取 `.env` 并传入 `TIANDITU_TOKEN`，Nginx 启动时根据
[配置模板](nginx/default.conf.template) 生成配置。Token 未设置或为空时，Compose 会报错。
修改 Token 后运行 `docker compose up -d --force-recreate proxy` 使其生效。

## 请求格式

```
http://localhost:8080/{layer}/{z}/{x}/{y}.png
```

`{layer}` 对应天地图图层：

| layer | 说明 |
|-------|------|
| `vec` | 矢量底图 |
| `cva` | 矢量注记 |
| `img` | 影像底图 |
| `cia` | 影像注记 |
| `ter` | 地形底图 |
| `cta` | 地形注记 |

## 缓存

默认缓存 100GB，30 天未访问自动淘汰。命中时响应头 `X-Cache-Status: HIT`，未命中为 `MISS`。

```bash
# 查看缓存占用
docker compose exec proxy du -sh /var/cache/nginx/tiles

# 清空缓存
docker compose down -v
```
