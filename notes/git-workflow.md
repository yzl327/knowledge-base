# 团队 Git 工作流规范

## 分支策略

基于 **Trunk-Based Development**：

```
main ← feature/* ← 个人开发
```

- `main` 始终可部署
- `feature/*` 生命周期尽量短（< 2 天），避免长驻分支
- 每天至少一次从 `main` 变基，减少冲突

## Commit 规范

```
<type>(<scope>): <subject>

feat(auth): add OAuth2 login support
fix(cart): correct total calculation on remove
refactor(api): extract request interceptor
```

允许的 type：`feat` `fix` `refactor` `docs` `style` `test` `chore` `perf`

## Code Review 流程

1. 提交 PR，附描述 + 截图（如有 UI 变更）
2. 至少一位同事 Approve
3. CI 全绿后由作者自己合并

> CR 关注点：逻辑正确性 > 安全 > 性能 > 可读性 > 风格（风格交给 Linter）。
