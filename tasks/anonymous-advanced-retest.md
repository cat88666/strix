# Energy Rent 高级匿名攻击面复测

仅测试用户授权的 `https://www.energy-rent.work`、`https://h5.energy-rent.work` 及同源共享 API。

## 安全限制

- 不进行密码爆破、撞库、凭据猜测或管理员登录尝试。
- 不删除、支付、退款、发货、修改真实内容或改变真实账户状态。
- 不做高强度压力、慢速连接耗尽或大规模并发；协议测试必须低频、短请求、可回滚。
- 已确认的订单、交易记录和联系表单问题只做单次回归，不重复制造大量记录。
- 需要认证的功能记录为 follow-up，不尝试绕过认证。

## 本轮专项目标

1. HTTP/HTTPS、Cloudflare、Host、Forwarded、X-Forwarded-Host、X-Real-IP 和规范化边界。
2. Web cache poisoning、cache deception、缓存键差异、Host/Origin/Vary 不一致。
3. 安全的 HTTP 请求边界/解析差异检查，避免走私压力和破坏性载荷。
4. CORS、CSRF、开放重定向、响应头注入和跨域状态变化。
5. 隐藏 API、导出/批量/搜索/分页/备用 HTTP 方法、API 文档和调试面。
6. 参数污染、重复键、类型混淆、mass assignment、prototype pollution、query-language 注入。
7. 公开新闻/主题/媒体/Markdown/富文本的 XSS 和 URL 协议处理；不写入真实后台内容。
8. 子域名、证书、DNS、源站暴露、文件名猜测和公开备份；保持低频。
9. 公开订单、交易、联系接口之间的低风险业务链分析；只用最小验证，不扩大数据写入。

## 证据要求

- 每个报告必须有可重复的请求/响应差异和明确影响。
- 把 confirmed、needs_follow_up、unexamined 分开。
- 不把单纯的宽松 Header、错误码或理论路径直接评为漏洞。
- 连续两轮没有新证据就停止并完成报告。
