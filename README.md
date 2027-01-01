# map-proxy-cache

Nginx 切片缓存代理，默认使用天地图，支持配置其他 XYZ 图源，Docker 一键启动。

## 使用

1. `git submodule update --init`，拉取地形代理源码
2. `cp .env.example .env`
3. 编辑 `.env`，配置影像和地形共用的 `TILE_API_KEY`。加载天地图高程瓦片需要此 Key 具备服务端高程访问权限
4. `docker compose up -d --build`，启动影像代理和地形服务

Docker Compose 自动读取 `.env` 并传入图源配置，Nginx 启动时根据
[配置模板](nginx/default.conf) 生成配置。上游 URL 和 Host 必须填写。
修改 `.env` 后运行 `docker compose up -d`。修改 Nginx 模板后运行
`docker compose up -d --force-recreate proxy`。
宿主机端口由 `PROXY_PORT` 控制，默认为 `8080`；端口冲突时可在 `.env` 中改为例如 `8082`，然后重建容器。

## 天地图地形服务

影像和地形共用 Nginx 的对外端口 `PROXY_PORT`，默认为 `8080`。Compose 会随代理启动 `terrain`，由 Nginx 将 `/terrain/` 转发给它。地形最高级别由 `TERRAIN_MAX_LEVEL` 控制，默认为 11（与天地图 `elv_c` 的真实最高有效层级一致）。

0～4 级提供全球零高程基础层；5 级及以上按天地图 `elv_c` 实际覆盖（中国陆地及周边）实时回源，Quantized Mesh 通过 `layer.json` 的 `metadataAvailability` 与瓦片内置 `metadata` 扩展向 Cesium 声明真实可用子块，GLB 地形通过 `.subtree` 位图声明子块可用性，避免客户端对海域或境外无数据区域发出 404 请求。

## 访问路由

访问 `http://localhost:8080/docs/` 浏览 API 文档和试调接口。页面通过 npmmirror 加载 Scalar，规范文件由代理同源提供，可在 `/docs/openapi.yaml` 下载。

下表路径均相对于 `http://localhost:8080`。如果修改了 `PROXY_PORT`，请使用配置的端口。

| 用途 | 路径 |
| --- | --- |
| Nginx 健康检查 | `/health` |
| XYZ 瓦片 | `/{layer}/{z}/{x}/{y}.png`（扩展名可省略） |
| 独立 3D Tiles 网格入口 | `/terrain/tileset.json` |
| 独立 3D Tiles 子级清单 | `/terrain/tiles/{z}/{x}/{y}.json` |
| 独立 3D Tiles 网格瓦片 | `/terrain/tiles/{z}/{x}/{y}.glb` |
| Quantized Mesh 客户端配置地址 | `/terrain/quantized-mesh/`（客户端从该地址加载 `layer.json`） |
| Quantized Mesh 图层清单 | `/terrain/quantized-mesh/layer.json` |
| Quantized Mesh 地形瓦片 | `/terrain/quantized-mesh/{z}/{x}/{y}.terrain` |
| GLB 地形入口 | `/terrain/3dtiles/tileset.json` |
| GLB 地形瓦片 | `/terrain/3dtiles/{hemisphere}/{level}/{x}/{y}.glb` |
| GLB 地形隐式分块子树 | `/terrain/3dtiles/{hemisphere}/{level}/{x}/{y}.subtree` |

默认图源下，`{layer}` 对应天地图图层。

| layer | 说明 |
| ------- | ------ |
| `vec` | 矢量底图 |
| `cva` | 矢量注记 |
| `img` | 影像底图 |
| `cia` | 影像注记 |
| `ter` | 地形底图 |
| `cta` | 地形注记 |

## 使用 Harbor 镜像

代理默认使用 `nginx:1.27-alpine`，地形构建默认使用 `node:22-bookworm-slim`。如果已将镜像同步到内网 Harbor，在 `.env` 中填写实际的仓库域名、项目和标签。

```dotenv
PROXY_IMAGE=harbor.example.com/maps/nginx:1.27-alpine
TERRAIN_NODE_IMAGE=harbor.example.com/maps/node:22-bookworm-slim
```

私有项目先运行 `docker login harbor.example.com`，再运行 `docker compose up -d --build`。

## 切换图源

在 `.env` 中配置：

| 变量 | 用途 |
| ------ | ------ |
| `TILE_UPSTREAM_URL` | 上游 URL 模板，支持 `$layer`、`$z`、`$x`、`$y` 和 `$tile_api_key` |
| `TILE_UPSTREAM_HOST` | 上游 Host 和 TLS SNI 域名，不含协议或端口 |
| `TILE_LOAD_BALANCE` | 默认 `1`，将天地图二维瓦片和三维地形回源分配到 `t0`–`t7`。设为 `0` 时使用固定上游 |
| `TILE_API_KEY` | 影像和地形共用的 API Key。需要上游鉴权或加载天地图高程瓦片时填写 |
| `TILE_DNS_RESOLVER` | DNS 地址，默认使用 Docker 内置 DNS `127.0.0.11` |

URL 必须使用单引号，防止 Compose 展开 Nginx 变量。例如，对于使用标准 XYZ 路径的图源：

```dotenv
TILE_UPSTREAM_URL='https://tiles.example.com/$z/$x/$y.png'
TILE_UPSTREAM_HOST=tiles.example.com
TILE_API_KEY=
```

将示例域名替换为实际图源。请求路径见[访问路由](#访问路由)。
URL 不使用 `$layer` 时，可使用任意图层名。缓存按完整上游 URL 区分，切换图源后不会返回旧图源切片。
当天地图 URL 和 Host 都指向 `t0`–`t7.tianditu.gov.cn` 之一时，二维代理按原始瓦片 URL 哈希等权选取回源域名。启停负载均衡可继续使用已有缓存。自定义二维图源使用配置的 URL 和 Host。

三维地形按全球瓦片坐标分配 `/mapservice/swdx` 回源，3D Tiles、GLB 和 Quantized Mesh 共用该分配逻辑及高程缓存。关闭负载均衡时，地形服务使用 `TILE_UPSTREAM_HOST` 中的天地图分片域名。配置自定义二维图源时，地形固定回源使用 `t0.tianditu.gov.cn`。
配置值会写入 Nginx 配置，请勿包含双引号、换行等 Nginx 配置语法字符。
目前支持 XYZ 坐标和 URL 参数鉴权；需要 TMS 坐标翻转或自定义鉴权请求头的图源仍需调整模板。

## 验证代理

启动代理后，在浏览器中打开本地的 [index.html](index.html)，页面会自动从 `http://localhost:8080` 请求瓦片。
若修改了 `PROXY_PORT`，请在「代理地址」中填入对应地址，然后点击「重新加载」或按回车键。

页面支持切换图层，并显示成功、失败的瓦片数量和最近请求的瓦片坐标。
加载页面需要能访问 `unpkg.com`，以获取 Leaflet 样式和脚本。
若页面来自 HTTPS 网站，浏览器可能会拦截对本机 HTTP 代理的请求；直接打开此 HTML 文件或通过本机 HTTP 服务访问。

## 缓存

| 资源 | Nginx 缓存 | 浏览器缓存 |
| --- | --- | --- |
| XYZ 瓦片成功响应 | 默认 30 天，受上游缓存头影响 | 365 天 |
| 地形瓦片成功响应 | 30 天 | 365 天 |
| 地形入口清单成功响应 | `BYPASS` | `no-cache` |
| 地形瓦片 `404` | 30 秒 | `no-store` |

响应头 `X-Cache-Status` 表示 Nginx 缓存状态，`HIT` 表示命中，`MISS` 表示未命中，`BYPASS` 表示跳过缓存。
以下三个地形入口清单会随 `TERRAIN_MAX_LEVEL` 变化，因此每次请求都跳过 Nginx 缓存，浏览器复用前也需重新验证。

- `/terrain/tileset.json`
- `/terrain/3dtiles/tileset.json`
- `/terrain/quantized-mesh/layer.json`

天地图 HTTPS 影像按分片复用回源连接，分片地址随 DNS 刷新。自定义代理镜像需要 Nginx 1.27.3 或更新版本。

XYZ 和地形共用磁盘缓存，默认以 10 GiB 为淘汰阈值，可在 `.env` 中设置 `TILE_CACHE_MAX_SIZE`，例如 `5g`。Nginx 分批淘汰旧缓存，磁盘占用可短时超过阈值。30 天未访问的条目也会自动淘汰。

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
