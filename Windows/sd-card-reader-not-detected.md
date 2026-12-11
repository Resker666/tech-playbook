# Windows 内置 SD 读卡器无法识别故障排查

## 1. 故障现象

排查日期：2026-12-11

操作系统：Windows 11

- 电脑内置 SD 卡槽此前可以正常使用。
- 插入 SD 卡后，系统没有任何响应。
- 使用外置 USB 读卡器可以正常读取同一张 SD 卡。
- 此前曾使用内置卡槽测试异常 SD 卡。

初步怀疑内置 SD 卡槽发生硬件损坏。

## 2. 排查过程

### 2.1 检查磁盘设备

通过磁盘管理或 DiskPart 查看系统是否识别到新的磁盘设备。

```powershell
diskpart
list disk
```

结果：插拔 SD 卡前后没有新增磁盘设备。

初步排除单纯的盘符分配问题，故障范围向底层读卡器及设备识别链路收缩。

### 2.2 检查当前在线设备

使用 PowerShell 查询当前存在的读卡器相关设备。

```powershell
Get-PnpDevice -PresentOnly | Where-Object {
    $_.FriendlyName -match 'SD|CardReader|Card Reader|Realtek'
} | Format-Table Status, Class, FriendlyName -AutoSize
```

结果：仅发现 Realtek 蓝牙、无线网卡和有线网卡设备，没有发现读卡器控制器。

注意：此时不能直接判断硬件损坏，因为设备名称筛选可能存在遗漏。

### 2.3 查询历史设备记录

去掉 `-PresentOnly` 参数，查询包括当前不在线设备在内的 PnP 设备记录。

```powershell
Get-PnpDevice | Where-Object {
    $_.FriendlyName -match 'SD|CardReader|Card Reader|Mass Storage|RTS52|O2Micro|Genesys'
} | Format-Table Status, Class, FriendlyName, InstanceId -AutoSize
```

查询结果：

```text
Status   Class        FriendlyName
Unknown  DiskDrive    SD SCSI Disk Device
Unknown  DiskDrive    SDHC SCSI Disk Device
Unknown  SCSIAdapter  BayHubTech Integrated MMC/SD controller
```

成功定位内置读卡器控制器：

```text
BayHubTech Integrated MMC/SD controller

PCI Vendor ID: 1217
PCI Device ID: 8621
```

系统保留了控制器的历史设备记录，但当前在线设备列表中没有发现该控制器。

故障范围进一步缩小至控制器、PCIe 设备识别、驱动及电源管理链路。

### 2.4 查询设备故障代码

```powershell
Get-PnpDevice -FriendlyName "*BayHubTech*" |
    Get-PnpDeviceProperty -KeyName DEVPKEY_Device_ProblemCode |
    Format-List
```

返回结果：

```text
KeyName : DEVPKEY_Device_ProblemCode
Type    : Empty
```

未获取到具体故障代码，无法通过该属性进一步确定根因。

注意：Empty 不代表设备正常，也不代表设备已经损坏。

### 2.5 重启系统并验证

重启电脑后，内置 SD 卡槽恢复正常。

使用硬件 ID 再次查询在线设备：

```powershell
Get-PnpDevice -PresentOnly | Where-Object {
    $_.InstanceId -match 'VEN_1217&DEV_8621'
}
```

返回结果：

```text
Status  Class        FriendlyName
OK      SCSIAdapter  BayHubTech Integrated MMC/SD controller
```

确认读卡器控制器恢复在线，SD 卡可以正常读取。

## 3. 故障结论

| 检查项 | 故障时 | 重启后 |
|---|---|---|
| SD 卡读取 | 失败 | 正常 |
| 内置控制器在线状态 | 不在线 | 在线 |
| 控制器状态 | Unknown | OK |
| 外置 USB 读卡器 | 正常 | 无需额外处理 |

本次故障通过系统重启恢复，无需重新安装驱动或维修硬件。

可能原因：

- 读卡器控制器进入异常状态。
- PCIe 设备识别异常。
- Windows 驱动或电源管理异常。
- 异常 SD 卡触发控制器异常。

上述原因均为推测，尚未定位具体根因，也无法确认异常 SD 卡与本次故障之间的因果关系。

## 4. 通用排查思路

对于存储设备、USB 外设、PCIe 外设等无法正常识别的问题，应采用分层排查方式。

```text
应用层：资源管理器、盘符
    ↑
存储层：磁盘设备、分区、文件系统
    ↑
驱动层：设备驱动、PnP 状态
    ↑
总线层：PCIe、USB、SDIO
    ↑
硬件层：控制器、供电、复位、触点
```

先通过现象确定故障所在层级，再针对该层进行排查，避免直接认定硬件损坏。

推荐排查顺序：

1. 通过替换法验证外设本身。
2. 检查系统是否生成对应设备节点。
3. 检查底层控制器是否在线。
4. 查询历史设备记录及异常状态。
5. 尝试重新扫描硬件。
6. 尝试重启、断电或控制器复位。
7. 必要时通过其他操作系统交叉验证。
8. 最后考虑硬件维修或更换。

## 5. 常用排查命令

### Windows

| 命令 | 用途 |
|---|---|
| `diskmgmt.msc` | 查看磁盘管理 |
| `devmgmt.msc` | 查看设备管理器 |
| `Get-PnpDevice` | 查询当前及历史设备 |
| `Get-PnpDevice -PresentOnly` | 查询当前在线设备 |
| `Get-PnpDeviceProperty` | 查询设备属性 |
| `pnputil /scan-devices` | 重新扫描硬件 |

### Linux

| 命令 | 用途 |
|---|---|
| `lsblk` | 查看块设备 |
| `lspci -nn` | 查看 PCI 设备及硬件 ID |
| `lsusb` | 查看 USB 设备 |
| `dmesg -w` | 实时观察内核日志 |
| `ls /sys/bus/pci/devices/` | 查看 PCI 设备节点 |
| `ls /sys/bus/mmc/devices/` | 查看 MMC/SD 设备节点 |

## 6. 经验总结

- 外设没有响应，不等于外设硬件已经损坏。
- 历史设备记录可以帮助定位当前已经掉线的控制器。
- 使用硬件 ID 查询设备比使用设备名称更加准确。
- 当底层控制器不在线时，应优先排查设备识别、供电、复位及驱动链路，而不是文件系统。
- 重启可以作为低成本的恢复和诊断手段，但恢复正常不等于根因已经定位。
- 测试异常存储介质时，优先使用可替换的外置读卡器，降低主机硬件损坏风险。

**核心原则：先定位故障层级，再定位故障原因；区分已确认的事实与推测，不要将故障恢复等同于根因解决。**
