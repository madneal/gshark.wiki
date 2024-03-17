# 快速使用

通过 Docker 可以实现服务的快速运行。为了实现 Docker MySql 数据的持久化，会在项目文件夹生成 `mysql` 文件夹用于保存 MySql 数据库文件。

```
docker-compose build && docker-compose up
```

# 特性

## proxy

GitHub 扫描支持系统代理，通过配置环境变量 `HTTP_PROXY`, `HTTPS_PROXY` 即可实现通过代理扫描。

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

