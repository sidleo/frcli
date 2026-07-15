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

# 测试
pytest tests/
```

## 架构要点

- **入口**: `frcli/cli.py` → Click 命令组
- **核心**: `frcli/client.py` → `FineReportClient` 类，封装所有 HTTP API 调用
- **认证**: `frcli/auth.py` → `TokenManager`，JWT token 缓存到 `~/.frcli/tokens/`
- **配置**: `frcli/config.py` → 多实例配置，路径 `~/.frcli/config.yaml`
- **命令组**: `frcli/commands/` → server, export, query, schedule, report

## FineReport API 关键路径

认证: `POST /webroot/decision/login` (JSON body: `username`, `password`)  
响应: `{"data": {"accessToken": "..."}}`  
后续请求: `Authorization: Bearer <token>` + 保留登录返回的 cookies

**重要**: 必须保留登录时的 cookies（`tenantId`, `login_by_decision`），否则请求会被重定向到 CAS。

## SSL 配置

永辉服务器使用内部 CA 证书。`client.py` 中的 `_configure_ssl()` 加载 `/tmp/yonghui.pem`（从 `/Users/zhang3/Downloads/cacerts` 提取）。

## 已验证的 API 端点

| 功能 | 端点 | 方法 |
|------|------|------|
| 文件列表 | `/v10/templates/all` | GET |
| 数据集定义 | `/view/report?reportlet=xxx&format=cpt` | GET |
| 报表导出 | `/view/report?reportlet=xxx&format=pdf/excel/...` | GET |
| 报表数据 | `/view/report?reportlet=xxx&format=excel` → openpyxl 解析 | GET |
| 定时任务列表 | `/v10/schedule/task/names` | GET |
| 定时任务搜索 | `/v10/schedule/task/search` | POST (json: `{taskName: xxx}`) |
| 创建定时任务 | `/v10/schedule/task` | POST |
| 删除定时任务 | `/v10/schedule/task/deletes` | POST (json: `{ids: [...]}`) |
| 执行定时任务 | `/v10/schedule/task/{id}/once` | POST |

## 不可用的 API

- `report upload` / `report delete` — 服务器不支持 Web API 操作
- `dataset preview` (`/v10/dataset/preview`) — 需要管理员权限，普通用户返回 `Fine-Dec_No_Privilege_Access_Page`

## 已知问题

- Token 缓存可能导致旧 token 被使用。遇到认证错误时先清除缓存: `rm -f ~/.frcli/tokens/*.json`
- `follow_redirects=False` 是必须的，否则 Authorization header 会丢失
- 导出 HTML 错误页面（非实际文件）时 HTTP 状态码仍是 200，需检查响应内容判断是否成功
