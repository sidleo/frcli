# frcli - FineReport CLI 工具

## 项目概述

Python CLI 工具，通过 HTTP API 与 FineReport 服务器交互。基于 Click + httpx + PyYAML + Rich。

## 快速命令

```bash
# 安装（开发模式）
pip install -e .

# 运行 CLI
frcli --help
frcli <command> --help
```

## 架构要点

- **入口**: `frcli/cli.py` → Click 命令组
- **核心**: `frcli/client.py` → `FineReportClient` 类，封装所有 HTTP API 调用
- **认证**: `frcli/auth.py` → `TokenManager`，JWT token 缓存到 `~/.frcli/tokens/`
- **配置**: `frcli/config.py` → 多实例配置，路径 `~/.frcli/config.yaml`
- **命令组**: `frcli/commands/` → server, export, schedule, report

## FineReport API 关键路径

认证: `POST /webroot/decision/login` (JSON body: `username`, `password`)  
响应: `{"data": {"accessToken": "..."}}`  
后续请求: `Authorization: Bearer <token>` + 保留登录返回的 cookies

**重要**: 必须保留登录时的 cookies（`tenantId`, `login_by_decision`），否则请求会被重定向到 CAS。

## SSL 配置

通过环境变量 `FRCLI_CA_CERT` 指定 CA 证书路径。不设置时使用系统默认信任链。

## 已验证的 API 端点

| 功能 | 端点 | 方法 |
|------|------|------|
| 文件列表 | `/v10/templates/all` | GET |
| 数据集定义 | `/view/report?reportlet=xxx&format=cpt` | GET |
| 报表导出 | `/view/report?reportlet=xxx&format=pdf/excel/...` | GET |
| 定时任务列表 | `/v10/schedule/task/names` | GET |
| 定时任务搜索 | `/v10/schedule/task/search` | POST (json: `{taskName: xxx}`) |
| 创建定时任务 | `/v10/schedule/task` | POST |
| 更新定时任务 | `/v10/schedule/task` | PUT (json 需包含 `id` 字段) |
| 删除定时任务 | `/v10/schedule/task/deletes` | POST (json: `{ids: [...]}`) |
| 执行定时任务 | `/v10/schedule/task/{id}/once` | POST |
| 执行历史 | `/v10/schedule/task/log/info` | POST |

## 不可用的 API

- `report upload` / `report delete` — 服务器不支持 Web API 操作
- `dataset preview` (`/v10/dataset/preview`) — 需要管理员权限

## 已知问题

- **Token 缓存过期是最常见问题**。遇到命令返回空数组 `[]` 时，先清除缓存: `rm -f ~/.frcli/tokens/*.json`
- `follow_redirects=False` 是必须的，否则 Authorization header 会丢失
- 导出 HTML 错误页面（非实际文件）时 HTTP 状态码仍是 200，需检查响应内容判断是否成功
- schedule update 需要在请求体中包含 `id` 字段，否则更新不生效
