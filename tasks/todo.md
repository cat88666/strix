# Strix 项目导读

- [x] 核对项目定位与架构
- [x] 区分适用场景与限制
- [x] 验证只读使用入口与报告格式

## 回顾
README 与本地查看器、报告写入代码已交叉核对；未启动扫描。

## Strix 源码更新

- [x] 核对当前分支、fork 和官方上游
- [x] 在不丢失本地文件的前提下执行快进更新
- [x] 验证更新结果

回顾：main 从 ffa35e2 快进到 a515620，与官方上游及 fork 同步；保留本地 tasks 文件，未安装或运行扫描器。

## 本地 Strix 源码安装

- [x] 核对本机工具链与源码开发安装要求
- [x] 使用项目推荐方式安装源码依赖（不启动 Strix 扫描）
- [x] 验证源码 CLI 可导入并显示版本/帮助
- [x] 向用户说明手动启动命令与尚需准备的运行时条件

## 回顾

计划已确认：本次只安装本地源码依赖并做 CLI 验证，不启动 Docker、扫描或其他服务。

回顾：执行 `make setup-dev` 成功；创建 `.venv`，安装 `strix-agent==1.8.0` 及开发依赖，并安装 `.git/hooks/pre-commit`。`uv run strix --version`、源码导入和 `--help` 均通过；未启动扫描或 Docker。

## 网关模型配置

- [x] 确认网关 API 根路径与可用模型
- [x] 写入 Strix 用户级配置并限制权限
- [x] 验证配置加载成功且密钥未回显

回顾：已写入 `~/.strix/cli-config.json`（权限 `600`），配置 OpenAI 兼容网关和 3 个对话模型；图片、视频、TTS 模型未加入 Strix 的文本 agent 路由。`GET /gateway/v1/models` 返回 200，Strix 配置读取验证通过；未发起扫描或模型对话请求。

修正：根据用户确认，网关已停用 Grok 模型；已将配置收敛为只使用 `openai/elysium-chat`，并验证 Strix 配置加载成功。

## 可迁移操作手册

- [x] 创建包含安装、配置、扫描、监控和故障处理命令的 Markdown 手册
- [x] 使用占位符保护 API key，不在文档中保存真实密钥

回顾：已创建 `tasks/strix-operations.md`，可复制到新电脑后按章节执行。

## 核心工作链路分析

- [x] 定位入口、运行协调器、代理和报告模块
- [x] 交叉核对调用关系、数据流与收尾行为
- [x] 汇总链路、边界与源码导航

回顾：以 a515620 核对 CLI/TUI、runner、模型/工具循环、协调器、沙箱及报告收尾；仅做静态源码追踪。

## 匿名深度黑盒复测

- [x] 记录本轮范围：仅匿名和认证边界，不爆破凭据、不猜测账号、不做高强度压力测试
- [x] 对订单创建、交易记录、联系表单限流做回归和扩展验证
- [x] 深挖跨租户、管理 API 暴露、XSS、RSS/SSRF、文件上传入口与会话边界
- [x] 检查运行状态、错误和最终报告

## 回顾

回顾：匿名 Deep 复测已完成，覆盖主站和 H5 共 58 个测试面，确认 3 个中危问题：H5 明文 HTTP/会话 Cookie、转发头绕过联系表单限流、伪造 Telegram 初始化数据创建订单。无运行错误；仍有 11 个缺口，需要账号或第二租户才能完成认证后授权、上传、RSS SSRF 和存储型 XSS 等测试。

## 高级匿名攻击面专项复测

- [x] 以主站和 H5 为目标，加载协议、缓存、Header、CORS、XSS、SSRF 和参数污染技能
- [x] 检查缓存投毒/欺骗、HTTP 解析边界、重定向、Host/Forwarded、备用方法和文档/备份面
- [x] 检查匿名公开内容、媒体、CORS、子域名/源站和受保护接口认证边界
- [x] 检查运行状态、最终报告和错误

## 回顾

高级匿名专项覆盖 61 个测试面，0 个新增确认漏洞；36 个无问题、3 个不适用、22 个需要认证或业务上下文。缓存投毒、请求走私、SSRF、XXE、RCE、开放重定向、CRLF、源站暴露和匿名 IDOR 均未确认。CORS、HTTP 降级/会话、富内容 XSS、上传/预览和认证后权限仍需账号闭环。

## 一次性测试账号与认证后深测

- [x] 检查主站、H5 和跨主机注册/认证流程
- [x] 仅在公开注册允许时尝试创建最多两个一次性普通账号；不绕过验证、不创建管理员账号
- [x] 深测认证边界、Token/Cookie、IDOR、订单、上传、预览、CSRF/CORS 和注销
- [x] 检查运行状态、漏洞报告和账号/业务记录清理状态

## 回顾

本轮覆盖 56 个测试面，最终确认 3 个中危问题：H5 明文会话降级、主站登录接口接受明文 HTTP、交易和运营元数据匿名泄露。未发现公开注册流程，因此没有创建测试账号；没有创建订单、支付、上传、内容或真实账号记录。认证后的 IDOR、管理权限、订单幂等、上传/预览、注销和 Token 过期仍需用户提供经批准的测试账号。
# 2026-12-10 Qwen4 beta 模型恢复与 Strix 切换

- [x] 核对 Strix 实际模型、Gateway beta 路由和新 4090 节点状态。
- [x] 恢复 `one-qwen4` 与 `one-qwen4-public`，验证 GPU 节点本地接口。
- [x] 验证香港 Gateway 的 `elysium-chat-beta` 公网请求并切换本机 Strix 配置。

回顾：502 根因是新 4090 节点重启后 Supervisor 的两个服务保持 `STOPPED`（配置为 `autostart=false`），不是模型映射或 Strix 扫描器故障。恢复后本地 Qwen 接口和香港公网 beta 路由均返回 `OK`；本机 `~/.strix/cli-config.json` 已切换为 `openai/elysium-chat-beta`。未重跑完整扫描，避免额外消耗模型额度。
# 2026-12-10 DeepSeek Harness 切换 Qwen4 beta

- [x] 核对本机 web profile 当前模型与 Gateway 地址。
- [x] 将默认模型、模型目录和压缩策略切换为 `elysium-chat-beta`。
- [x] 重启本地 Harness 并验证 web 服务恢复。

回顾：本机 `/Users/mac/.dsh/profiles/web/cordis.patch.yml` 原有 3 处 `elysium-chat` 已统一改为 `elysium-chat-beta`；保留原 Gateway 地址和凭据引用。Harness 0.2.2-rc.5 重启成功，3080 恢复监听；未发起长任务或真实业务操作。
# 2026-12-11 Strix 上下文安全边界调整

- [x] 将 beta 模型的 fallback context 调低到 88000。
- [x] 调整压缩缓冲/保留参数并显式开启自动压缩。
- [x] 验证本机配置可被 Strix 1.8.0 加载。

回顾：本机 `~/.strix/cli-config.json` 已设置 `STRIX_CONTEXT_AUTO_COMPACT=true`、`STRIX_CONTEXT_FALLBACK_TOKENS=88000`、`STRIX_CONTEXT_BUFFER_TOKENS=16000`、`STRIX_CONTEXT_KEEP_TOKENS=3000`。未重跑扫描；之前的 `asbaonline-org_31ac` 已因上游 98304 context overflow 失败，不能续作假定为成功。
# 2026-12-11 新建 standard 扫描验证上下文配置

- [x] 不复用失败的 `asbaonline-org_31ac`，创建新运行 `asbaonline-org_51da`。
- [x] 使用 beta 模型、standard 模式、60 回合和 10 美元预算启动。
- [x] 验证前 4 次模型请求均 HTTP 200，未出现上下文超限。

回顾：新任务正在运行；前四次请求均使用 `openai/elysium-chat-beta`，累计约 236K tokens，初始阶段正常。后续结果需以该新目录的最终 `run.json` 和报告为准。
