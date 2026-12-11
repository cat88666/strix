# Strix 本地操作手册

适用于在新 Mac 上重新安装、配置并运行本地 Strix。

> 仅测试自己拥有或明确获授权的目标。线上生产环境优先使用 staging，并提前排除支付、删除、发邮件和第三方 SSO 等范围。

## 1. 安装 Docker Desktop（macOS）

Strix 的本地 sandbox 依赖 Docker Desktop。

```bash
brew install --cask docker
open -a Docker
```

等待 Docker Desktop 启动后验证：

```bash
docker info
docker --version
```

## 2. 获取并安装 Strix 源码

```bash
cd /Users/mac/ai
git clone https://github.com/usestrix/strix.git
cd /Users/mac/ai/strix
```

如果源码已经存在：

```bash
cd /Users/mac/ai/strix
git status
```

安装 Python 依赖和开发环境：

```bash
make setup-dev
```

等价命令：

```bash
uv sync
uv run pre-commit install
```

验证安装：

```bash
uv run strix --version
uv run strix --help
uv run python -c 'import strix; print("source import: ok")'
```

## 3. 配置 LLM 网关

Strix 用户级配置文件：

```text
~/.strix/cli-config.json
```

配置文件权限应为 `600`，不要提交到 Git，也不要把真实 API key 写进项目文档。

### 当前网关配置模板

模型 ID 必须以网关支持列表为准。当前主 Agent 使用 Claude Sonnet 5.5，其他 Agent 使用 Claude Haiku 5.5。

```bash
mkdir -p ~/.strix
cat > ~/.strix/cli-config.json <<'JSON'
{
  "env": {
    "STRIX_LLM": "anthropic/claude-sonnet-5-5",
    "STRIX_EFFORT_LLMS": "anthropic/claude-haiku-5-5",
    "LLM_API_BASE": "https://api.coke2.cn",
    "LLM_API_KEY": "替换成你的 API key",
    "STRIX_API_TYPE": "chat_completions"
  }
}
JSON
chmod 600 ~/.strix/cli-config.json
```

Strix 使用 `LLM_API_KEY` 传递密钥；`ANTHROPIC_AUTH_TOKEN` 是 Claude Code 的变量名，不能直接替代 Strix 配置字段。

验证配置，但不打印密钥：

```bash
cd /Users/mac/ai/strix
uv run python -c 'from strix.config.loader import load_settings; s=load_settings(); print("model:", s.llm.model); print("effort_models:", ",".join(s.llm.effort_models)); print("api_base:", s.llm.api_base); print("api_key_present:", bool(s.llm.api_key))'
```

检查网关模型列表：

```bash
curl -sS \
  -H "Authorization: Bearer $LLM_API_KEY" \
  "https://你的网关域名/gateway/v1/models"
```

## 4. 黑盒测试线上 Web 地址

### 快速测试

```bash
cd /Users/mac/ai/strix
uv run strix -n \
  -t https://example.com \
  --scan-mode quick \
  --max-budget 10
```

### 标准测试

```bash
cd /Users/mac/ai/strix
uv run strix -n \
  -t https://example.com \
  --scan-mode standard \
  --max-budget 20
```

### 带测试账号和范围限制

```bash
uv run strix -n \
  -t https://staging.example.com \
  --scan-mode standard \
  --max-budget 20 \
  --instruction "使用测试账号 qa@example.com / TEST_PASSWORD 登录。只测试 /app 和 /api；不要访问支付、删除数据、发送邮件或修改真实用户数据。重点测试越权、IDOR、认证绕过、注入和 SSRF。"
```

### 本机开发服务

```bash
uv run strix -n \
  -t http://host.docker.internal:3000 \
  --scan-mode quick \
  --max-budget 10
```

始终使用 `-n`，避免 TUI 交互阻塞；始终设置 `--max-budget`。

## 5. 查看扫描状态

列出最近的运行目录：

```bash
find /Users/mac/ai/strix/strix_runs -mindepth 1 -maxdepth 1 -type d -print
```

检查某次运行状态：

```bash
RUN=/Users/mac/ai/strix/strix_runs/运行目录名
jq '{status,finished_at,llm_usage}' "$RUN/run.json"
tail -n 100 "$RUN/strix.log"
```

检查进程和 Docker 容器：

```bash
ps -axo pid,state,etime,%cpu,command | grep '[s]trix'
docker ps
```

正常日志通常包含：

```text
outcome=success status=200 model=openai/elysium-chat
status: running
```

常见情况：

- `Vulnerabilities 0`：目前尚未发现，不代表扫描已完成。
- `outcome=error` 后出现自动 retry：可能是临时网络错误，观察后续是否恢复 `outcome=success`。
- `403 I'm sorry, I can't help with that request.`：模型拒绝安全测试请求，需要更换允许授权安全测试的模型。
- `LiteLLM cost estimate unavailable`：网关没有提供价格信息，成本可能显示为 `$0`，但不代表没有真实费用。

## 6. 查看结果

扫描完成后，先看总报告：

```bash
less "$RUN/penetration_test_report.md"
```

其他结果：

```text
$RUN/vulnerabilities/     # 每个已验证漏洞的详情和 PoC
$RUN/vulnerabilities.json # 结构化漏洞结果
$RUN/findings.sarif       # SARIF 2.1.0
$RUN/run.json             # 状态、目标、token 和成本
```

退出码：

- `0`：本次覆盖范围内没有已验证漏洞
- `1`：运行错误
- `2`：发现已验证漏洞

## 7. 暂停、停止和恢复

在运行扫描的终端：

```text
Ctrl+C   停止扫描
Ctrl+Z   暂停进程，不建议用于正常结束
```

查看 shell 中被暂停的任务：

```bash
jobs -l
```

恢复暂停任务到前台：

```bash
fg %1
```

## 8. 重新安装或修复依赖

```bash
cd /Users/mac/ai/strix
uv sync
uv run strix --version
```

如果 Docker sandbox 镜像损坏，可重新拉取：

```bash
docker pull ghcr.io/usestrix/strix-sandbox:1.4.2
```

## 9. 安全注意事项

- 不要把 API key 写入 Git、README 或截图。
- 如果 key 曾经粘贴到公开位置，应立即在网关后台撤销并重新生成。
- 不要对未授权的第三方站点进行扫描。
- 生产站点测试前先取得书面授权，并设置明确的排除范围。
- 测试账号应使用专门的、无真实数据的账号。
