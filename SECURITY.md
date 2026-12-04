# Security Policy

## 支持范围

安全修复优先发布在 `main` 分支。请先确认问题可以在最新版本复现。

## 报告漏洞

请不要通过公开 Issue 披露未修复漏洞。使用 GitHub 仓库的 **Security → Report a vulnerability** 私密报告入口，并提供影响范围、复现步骤和建议修复方式。维护者会尽快确认报告。

## 部署责任

- 生产环境必须使用独立、稳定且不少于 32 字符的 `JWT_SECRET` 与 `MODEL_CONFIG_ENCRYPTION_KEY`。
- 必须通过 HTTPS 暴露服务，并设置 `COOKIE_SECURE=1`。
- SSO 自动按邮箱关联仅应在信任身份提供方已验证邮箱时开启。
- 对公网部署时应在反向代理或网关配置限流、请求体限制和安全响应头。
- 用户配置的模型 Base URL 会由后端访问；不受信任的多租户场景应增加网络出口白名单与 SSRF 防护。
