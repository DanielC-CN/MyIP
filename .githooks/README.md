# Pre-commit Hooks (gitleaks)

## 安装
每个 clone 完的开发者需要执行:
```bash
git config core.hooksPath .githooks
```

## 作用
- `pre-commit`: 用 gitleaks 扫描暂存区，发现 secrets 阻止 commit

## 误报跳过
确认是误报时:
```bash
git commit --no-verify
```

## 维护
- gitleaks 安装: `brew install gitleaks` / `apt install gitleaks` / 官网下载
- 规则更新: gitleaks 默认规则已覆盖 100+ 种 secrets
