# Codex SSH 远程连接：修改身份文件

## 场景与功能限制

2026-12-23 实测：Windows 上的 Codex SSH 远程连接需要为已有主机切换私钥。当前使用的 Codex GUI 不支持修改已有主机的 IdentityFile；直接编辑 OpenSSH 配置后连接成功。具体客户端版本未记录，不代表后续版本仍有此限制。

## 解决方案

在 PowerShell 中打开 SSH 配置：

```powershell
notepad $env:USERPROFILE\.ssh\config
```

找到目标 Host，仅修改 IdentityFile，保留原有 HostName、User、Port 等配置。以下为脱敏示例：

```ssh-config
Host ubuntu-remote
    HostName 192.0.2.10
    User developer
    Port 22
    IdentityFile ~/.ssh/id_ed25519_ubuntu
```

保存后，在 Codex 中重新连接目标主机。不要将另一台主机的 IP 一并复制过去。

## 验证与排查

```powershell
ssh -G ubuntu-remote | findstr identityfile
ssh -v ubuntu-remote
```

第一条查看有效配置中的身份文件，第二条查看连接与认证过程。若存在多个 IdentityFile，可检查其他匹配的 Host 配置；必要时使用 IdentitiesOnly yes 限制代理提供的额外密钥。

目标服务器对应用户的 ~/.ssh/authorized_keys 必须包含所选私钥对应的公钥。不要上传或共享私钥。

## 实测结论

GUI 不支持该项编辑；手动修改 config 后 Codex 连接成功。上述诊断命令为补充排查建议，并非本次均已执行的步骤。
