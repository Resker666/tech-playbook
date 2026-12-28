# Codex 桌面端：更换 API Key

## 场景与功能限制

2026-12-28 实测：Windows 上的 Codex 桌面端使用自定义模型提供商，需更换 API Key。设置 → 编码 → 模型提供商 → 查看配置中，配置为只读，身份验证显示「由外部配置」，无法直接在 GUI 中编辑密钥。

## 解决方案

1. 完全退出 Codex 桌面端（关闭应用，不必退出登录）。
2. 按 `Win + R`，输入 `%USERPROFILE%\.codex` 并回车，找到 `auth.json`。也可在 PowerShell 中打开：

   ```powershell
   notepad "$env:USERPROFILE\.codex\auth.json"
   ```

3. 在已有的 `auth.json` 中，仅替换存放旧 API Key 的字段值，保留其他字段及 JSON 格式；不要覆盖整个文件。
4. 保存文件，重新打开 Codex，发送一条测试请求，确认模型可以正常返回。

## 注意事项

- 优先检查 `config.toml` 中的模型提供商认证配置。如果使用环境变量、外部认证程序或其他凭据存储方式，本方法不一定适用；如果设置了 `CODEX_HOME`，应检查对应目录。
- 保留原有 `config.toml`、`sessions/`、`archived_sessions/` 及其他会话元数据，不删除整个 `.codex` 目录，也不需要重新安装客户端。更换密钥前可在安全的本地位置备份。
- `auth.json` 含敏感认证信息，不要上传到 GitHub、发送给他人或在截图中展示实际密钥。不要将含密钥的备份存放在共享目录。
- 如果更换密钥后仍出现 `404 Not Found` 或 `Model ... is not supported by any configured account in this group`，检查网关账户组是否支持所选模型；该报错不必然代表 API Key 无效。

## 实测结论

修改 `auth.json` 中的 API Key 后，Codex 恢复正常使用，无需通过 GUI 退出登录。客户端版本未记录；历史会话是否全部可见未单独验证。以上备份及重启步骤为安全操作建议，并非宣称本次逐项执行。
