# map-proxy-cache

Nginx 切片缓存代理，默认使用天地图，支持配置其他 XYZ 图源，Docker 一键启动。

## 使用

1. `cp .env.example .env`
2. 编辑 `.env`，把 `TILE_API_KEY` 的 `YOUR_TOKEN_HERE` 换成你的天地图 token
3. `docker compose up -d`

Docker Compose 自动读取 `.env` 并传入图源配置，Nginx 启动时根据
[配置模板](nginx/default.conf) 生成配置。上游 URL 和 Host 必须填写。
修改配置后运行 `docker compose up -d --force-recreate proxy` 使其生效。
旧版 `.env` 的 `TIANDITU_TOKEN` 请迁移为 `TILE_API_KEY`，并补齐示例中的上游 URL 和 Host。
宿主机端口由 `PROXY_PORT` 控制，默认为 `8080`；端口冲突时可在 `.env` 中改为例如 `8082`，然后重建容器。

## 使用 Harbor 镜像

默认使用 `nginx:1.27-alpine`。如果已将镜像同步到内网 Harbor，在 `.env` 中填写实际的仓库域名、项目和标签。

```dotenv
PROXY_IMAGE=harbor.example.com/maps/nginx:1.27-alpine
```

私有项目先运行 `docker login harbor.example.com`，再运行 `docker compose up -d`。

## 切换图源

在 `.env` 中配置：

| 变量 | 用途 |
| ------ | ------ |
| `TILE_UPSTREAM_URL` | 上游 URL 模板，支持 `$layer`、`$z`、`$x`、`$y` 和 `$tile_api_key` |
| `TILE_UPSTREAM_HOST` | 上游 Host 和 TLS SNI 域名，不含协议或端口 |
| `TILE_API_KEY` | API Key 或 Token，无需鉴权时留空 |
| `TILE_DNS_RESOLVER` | DNS 地址，默认使用 Docker 内置 DNS `127.0.0.11` |

URL 必须使用单引号，防止 Compose 展开 Nginx 变量。例如，对于使用标准 XYZ 路径的图源：

```dotenv
TILE_UPSTREAM_URL='https://tiles.example.com/$z/$x/$y.png'
TILE_UPSTREAM_HOST=tiles.example.com
TILE_API_KEY=
```

将示例域名替换为实际图源。请求入口仍为 `/{layer}/{z}/{x}/{y}.png`；
URL 不使用 `$layer` 时，可使用任意图层名。缓存按完整上游 URL 区分，切换图源后不会返回旧图源切片。
配置值会写入 Nginx 配置，请勿包含双引号、换行等 Nginx 配置语法字符。
目前支持 XYZ 坐标和 URL 参数鉴权；需要 TMS 坐标翻转或自定义鉴权请求头的图源仍需调整模板。

## 请求格式

```bash
http://localhost:8080/{layer}/{z}/{x}/{y}.png
```

以上地址使用默认端口；若修改了 `PROXY_PORT`，请将 `8080` 替换为对应端口。

默认图源下，`{layer}` 对应天地图图层：

| layer | 说明 |
| ------- | ------ |
| `vec` | 矢量底图 |
| `cva` | 矢量注记 |
| `img` | 影像底图 |
| `cia` | 影像注记 |
| `ter` | 地形底图 |
| `cta` | 地形注记 |

## 验证代理

启动代理后，在浏览器中打开本地的 [index.html](index.html)。在「代理地址」中填写
`http://localhost:8080`（若修改了 `PROXY_PORT`，使用对应端口），然后点击「重新加载」。
页面当前预填地址为 `http://localhost:8090`，不会自动读取 `.env`。

页面支持切换图层，并显示成功、失败的瓦片数量和最近请求的瓦片坐标。
加载页面需要能访问 `unpkg.com`，以获取 Leaflet 样式和脚本。
若页面来自 HTTPS 网站，浏览器可能会拦截对本机 HTTP 代理的请求；直接打开此 HTML 文件或通过本机 HTTP 服务访问。

## 缓存

磁盘切片缓存默认以 10 GiB 为淘汰阈值，可在 `.env` 中设置 `TILE_CACHE_MAX_SIZE`，例如 `5g`。Nginx 分批淘汰旧缓存，磁盘占用可短时超过阈值。30 天未访问的条目也会自动淘汰。命中时响应头 `X-Cache-Status: HIT`，未命中为 `MISS`。

Docker 日志每 10 MB 轮转，最多保留 3 个文件。修改配置后运行 `docker compose up -d` 应用。

```bash
# 查看缓存占用
docker compose exec proxy du -sh /var/cache/nginx/tiles

# 清空缓存
docker compose down -v
```

## 许可证

本项目基于 [Apache License 2.0](LICENSE) 发布，版权归 Copyright 2026 ProblemPrincipal 所有。
重新分发时请同时保留 [NOTICE](NOTICE) 文件中的署名信息。
