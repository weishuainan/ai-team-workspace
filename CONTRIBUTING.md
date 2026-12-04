# Contributing

感谢你帮助改进 AI Team Workspace。

## 开发流程

1. Fork 仓库并从 `main` 创建功能分支。
2. 后端修改需补充或更新 `backend/tests/` 中的测试。
3. 不要提交 `.env`、数据库、模型密钥、SSO Client Secret 或用户数据。
4. 提交前运行：

```bash
cd backend && python -m unittest discover -s tests -v
cd ../frontend && npm run lint && npm run build
```

5. Pull Request 请说明问题、方案、验证结果以及是否包含数据迁移或配置变更。

## 兼容性

- Python 3.11+
- Node.js 18+
- SQLite 用于本地开发；生产环境推荐 PostgreSQL。
- 认证扩展应优先使用 OIDC/OAuth 标准，不接受绑定特定企业内部 SDK 的实现。

提交代码即表示你同意按仓库的 MIT License 发布贡献。
