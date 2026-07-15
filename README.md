# frcli - FineReport CLI 工具

让 agent 通过命令行与 FineReport 服务器交互。

## 安装

```bash
cd frcli
pip install -e .
```

## 快速开始

### 1. 添加服务器实例

```bash
frcli server add prod --url http://localhost:8705 --username admin --password xxx --set-default
```

### 2. 测试连接

```bash
frcli server test
```

### 3. 导出报表

```bash
# 导出为 PDF
frcli export pdf //doc//GettingStarted.cpt -o report.pdf

# 带参数导出
frcli export excel //doc//Sales.cpt -o sales.xlsx --params '{"region":"华东"}'

# 批量导出
frcli export batch ./manifest.yaml
```

### 4. 查询数据

```bash
frcli query run //doc//Sales.cpt --params '{"region":"华东"}' -f json
```

### 5. 管理报表文件

```bash
frcli report list /doc/
frcli report upload ./report.cpt //doc//report.cpt
frcli report delete //doc//old_report.cpt
```

### 6. 管理定时任务

```bash
frcli schedule list
frcli schedule run <task_id>
frcli schedule history <task_id>
```

## 配置文件

配置文件路径: `~/.frcli/config.yaml`

```yaml
default: prod
instances:
  prod:
    url: "http://localhost:8705"
    username: "admin"
    password: "xxx"
    workspace: "/webroot"
  dev:
    url: "http://fr-dev:8705"
    username: "admin"
    password: "dev_pass"
```

## 命令参考

### 全局选项

- `-i, --instance NAME` - 指定 FineReport 实例
- `-v, --verbose` - 详细输出
- `--version` - 显示版本号

### server 命令

- `frcli server list` - 列出所有实例
- `frcli server add NAME --url URL --username USER` - 添加实例
- `frcli server remove NAME` - 删除实例
- `frcli server set-default NAME` - 设置默认实例
- `frcli server test [NAME]` - 测试连接

### export 命令

- `frcli export pdf REPORT [-o FILE] [--params JSON]`
- `frcli export excel REPORT [-o FILE] [--params JSON]`
- `frcli export word REPORT [-o FILE] [--params JSON]`
- `frcli export image REPORT [-o FILE] [--params JSON]`
- `frcli export csv REPORT [-o FILE] [--params JSON]`
- `frcli export batch MANIFEST`

### query 命令

- `frcli query run REPORT [--params JSON] [-f json|csv|table]`
- `frcli query columns REPORT [--params JSON]`

### schedule 命令

- `frcli schedule list`
- `frcli schedule get TASK_ID`
- `frcli schedule create CONFIG`
- `frcli schedule delete TASK_ID`
- `frcli schedule run TASK_ID`
- `frcli schedule history TASK_ID [--limit N]`

### report 命令

- `frcli report list [DIRECTORY]`
- `frcli report info REPORT`
- `frcli report upload LOCAL REMOTE`
- `frcli report delete REPORT`
- `frcli report download REMOTE [-o LOCAL]`

## Agent 集成

CLI 输出为 JSON 格式，方便 agent 解析:

```json
{
  "status": "ok",
  "action": "export",
  "format": "pdf",
  "report": "//doc//report.cpt",
  "file": "/path/to/report.pdf"
}
```

错误输出:

```json
{
  "status": "error",
  "error": {
    "code": "AUTH_FAILED",
    "message": "用户名或密码错误"
  }
}
```

退出码:
- 0: 成功
- 1: 业务错误
- 2: 配置错误
- 3: 连接错误

## 故障排除

### 命令返回空数组 `[]`

**最常见的原因：token 缓存过期。** 遇到 `schedule list`、`report list` 等命令返回空数组时，先清除 token 缓存：

```bash
rm -f ~/.frcli/tokens/*.json
```

然后重新运行命令。

### SSL 连接问题

可通过环境变量 `FRCLI_CA_CERT` 指定 CA 证书路径：

```bash
export FRCLI_CA_CERT=/path/to/ca-cert.pem
```
