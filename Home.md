# 快速使用

## 一键部署（推荐）

```bash
# 方式一：Docker quick，后台构建并启动 mysql/server/web
./scripts/quick-docker.sh

# 自定义管理员账号（无需再走浏览器初始化页面）
./scripts/quick-docker.sh --admin-user myadmin --admin-password 'S3cret!'

# 需要同时启动扫描容器
./scripts/quick-docker.sh --with-scan

# 方式二：Release quick，下载匹配当前系统的 release 包，配置 Nginx 并在后台启动后端
./scripts/quick-release.sh
```

## Docker 部署

也可以直接使用 Docker Hub 上发布的镜像，无需本地构建：

```bash
export GSHARK_VERSION=v2.1.11
docker compose pull server web
docker compose up -d mysql server web

# 数据库初始化完成后再启动扫描器
docker compose up -d scan
```

`server` 和 `scan` 共用 `dongne/gshark` 镜像，前端使用 `dongne/gshark-web`。建议将 `GSHARK_VERSION` 固定到具体 release 版本，以保证部署可复现。

为了实现 Docker MySQL 数据的持久化，会在项目文件夹生成 `mysql` 文件夹用于保存 MySQL 数据库文件。

> 数据库初始化完成之前，scan 容器会退出，需要在数据库初始化完成后重启 scan 容器。

# 特性

## 多平台扫描

支持 GitHub、GitLab、Searchcode、Postman 等多个平台的敏感信息扫描，可以针对不同平台配置对应的 token 和规则。

## proxy

GitHub 扫描支持系统代理，通过配置环境变量 `HTTP_PROXY`, `HTTPS_PROXY` 即可实现通过代理扫描。

## GitHub 限流自动重试

GitHub 搜索触发 rate limit 时，scanner 会自动重试当前分页，而不是直接丢弃该页结果。仍建议减少规则噪声、缩小搜索范围以降低触发限流的概率。

## GitLab 全局搜索与降级爬取

GitLab 的全局代码搜索（`scope=blobs`）依赖 Advanced Search / Elasticsearch，GitLab.com 默认不开启（即使付费账号也一样），自建 GitLab 实例则取决于是否配置了该能力。

GShark 每个扫描周期会优先尝试全局搜索：

- 如果账号/实例支持全局搜索（自建已开启 Elasticsearch，或 GitLab.com 已开通 Advanced Search），可以获得完整的全局搜索结果。
- 如果服务端返回不支持（`Scope not supported without Elasticsearch!`），GShark 会自动降级为逐个爬取近期活跃的公开项目并在项目内搜索，无需手动切换。

降级爬取的范围可以通过 `config.yaml` 中 `search` 下的两个配置项控制：

```yaml
search:
  gitlab-discover-pages: 5   # 每个周期发现项目的分页数量
  gitlab-batch-size: 50      # 每个周期搜索的项目数量
```

两项均可留空，留空时分别使用默认值 5 和 50。项目池被搜索完一轮后会自动重置，循环爬取。

# 任务管理

## 新增任务

<img width="1623" alt="image" src="https://github.com/madneal/gshark/assets/12164075/14bb0d22-7ebf-4fab-88b8-9033f1b2fdef">

通过新增任务，可以创建不同类型的任务。每种任务任务类型只能创建一个任务。可以控制任务的启动和停止。

<img width="995" alt="image" src="https://github.com/madneal/gshark/assets/12164075/421f7b59-94e4-447b-9070-db605563faf6">

添加相应的任务之前，应该确保你已经创建对应扫描的 token 已经相应的规则。比如需要启动 `github` 类型任务，那应该创建 `github` 的 token 以及 `github` 类型的 rule。

# 规则管理

<img width="1486" alt="image" src="https://github.com/madneal/gshark/assets/12164075/3c11db3e-2d5a-43e1-a912-07c4e1917e21">

<img width="1009" alt="image" src="https://github.com/madneal/gshark/assets/12164075/f31d06f8-79fc-4487-ac3b-a32b706326dd">

通过规则管理，可以进行扫描规则的配置。亦可以通过规则导入功能，实现规则的批量导入。规则的配置目前都是以关键词为主，配置关键词即可。

# 权限管理

GShark 的权限管理包括前端的菜单权限以及 API 的权限。
