# VS Code 源代码管理不显示 Git 改动

## 1. 问题现象

使用 VS Code Remote SSH 开发时，源代码管理显示大量第三方库仓库，但主工程代码修改未正常显示。手动打开仓库后问题仍存在。

## 2. 问题排查

```bash
git rev-parse --show-toplevel
git status --short
git branch -vv
git fetch
git status
```

## 3. 实际解决方法

本次使用 release 分支，本地分支落后于远程分支。确认本地修改安全、了解合并风险后执行：

```bash
git pull
```

更新完成后，VS Code 源代码管理恢复正常。

## 4. 原因分析

本地 release 分支未同步至最新状态。但分支落后通常不会直接导致本地改动无法显示，也可能是 git pull 触发了 VS Code 仓库状态刷新。具体底层原因尚未确认。

## 5. 其他排查方法

如果更新分支后仍存在问题，在命令面板执行：

- Git: Open Repository
- Git: Show Git Output
- Developer: Reload Window

检查 VS Code Git 自动检测配置（合并到已有 settings.json）：

```json
{
    "git.enabled": true,
    "git.autoRepositoryDetection": true,
    "git.openRepositoryInParentFolders": "always"
}
```

Remote SSH 场景还需检查远程设置。本次并未确认需要修改这些配置。

## 6. 经验总结

优先检查 Git 本身的状态，再排查 VS Code 配置。不要盲目修改配置、重新初始化仓库或删除 .git 目录。

记录日期：2026-12-22
