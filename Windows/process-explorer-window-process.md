# 使用 Process Explorer 定位 Windows 弹窗所属进程

## 1. 问题场景

排查日期：2026-12-18

- Windows 桌面突然出现广告弹窗，无法仅凭窗口内容确认是哪个软件弹出的。
- 普通任务管理器不便将某个未知窗口与后台进程直接对应起来。

本次实际使用 Process Explorer 的窗口定位功能，成功找到了弹窗所属进程。

## 2. 工具

Process Explorer 是 Microsoft Sysinternals 提供的 Windows 进程分析工具。

官方下载：[Process Explorer](https://learn.microsoft.com/zh-cn/sysinternals/downloads/process-explorer)

下载后解压，在 x64 Windows 上运行 `procexp64.exe`。如权限不足，可尝试以管理员身份运行。

## 3. 定位步骤

1. 保持目标弹窗打开，不要先点击广告或关闭窗口。
2. 启动 Process Explorer。
3. 在工具栏找到准星图标 **Find Window's Process (drag over window)**。
4. 按住准星图标，将鼠标拖到目标窗口的内容区域，然后松开。
5. Process Explorer 会自动选中该窗口所属的进程。
6. 双击选中的进程，打开 Properties，查看进程信息。

```text
未知弹窗
    ↓ 拖动准星
窗口所属进程
    ↓ Properties
进程路径 / PID / 命令行 / 父进程
    ↓
确认实际软件来源
```

## 4. 如何确认软件来源

| 信息 | 用途 |
|---|---|
| Process / PID | 识别当前进程实例 |
| Path | 查看可执行文件的实际路径 |
| Command line | 查看进程的启动参数 |
| Parent | 追溯启动该进程的父进程 |
| Company / Verified Signer | 辅助识别软件厂商及签名状态 |

窗口所属进程可能只是软件的子进程、WebView 宿主或浏览器进程，因此还应结合路径、命令行和父进程确认软件来源，而不是只看进程名或广告品牌。签名和厂商信息也不能单独证明程序安全。

## 5. 后续处理

确认来源后，优先检查对应软件的广告、推荐和通知设置；不需要该软件时，可通过 Windows 设置中的已安装应用正常卸载。

若关闭广告后无法定位，可等待它再次出现，再重复上述步骤。不要仅凭可疑进程名结束系统进程或直接删除程序文件。

## 6. 经验总结

该方法不仅适用于桌面广告，也适用于来源不明的悬浮窗、更新提示、错误对话框等窗口。

**核心原则：通过窗口定位进程，再通过进程信息追溯软件来源。**

参考：[Microsoft Sysinternals 窗口定位功能说明](https://learn.microsoft.com/en-us/sysinternals/resources/archive/v07n01)。
