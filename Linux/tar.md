# tar 文件打包与压缩

## 常用命令

| 操作 | 命令 |
|---|---|
| 压缩单个文件 | `tar -czvf archive.tar.gz file.txt` |
| 压缩目录 | `tar -czvf archive.tar.gz directory/` |
| 压缩多个文件 | `tar -czvf archive.tar.gz file1 file2` |
| 压缩当前目录 | `tar -czvf ../archive.tar.gz .` |
| 解压文件 | `tar -xzvf archive.tar.gz` |
| 解压到指定目录 | `tar -xzvf archive.tar.gz -C /tmp/` |
| 查看压缩包内容 | `tar -tzvf archive.tar.gz` |
| 仅打包，不压缩 | `tar -cvf archive.tar directory/` |

## 参数说明

| 参数 | 作用 |
|---|---|
| `-c` | 创建归档 |
| `-x` | 解包 |
| `-z` | gzip 压缩或解压 |
| `-v` | 显示处理过程 |
| `-f` | 指定归档文件名 |
| `-t` | 查看归档内容 |
| `-C` | 切换工作目录 |
| `-j` | 使用 bzip2 |
| `-J` | 使用 xz |

## 实际开发场景

### 嵌入式设备日志打包

```bash
tar -czf /tmp/logs.tar.gz -C /var/log .
```

去掉 `-v`，避免输出大量文件名。

### 压缩目录但不包含外层目录

```bash
tar -czvf archive.tar.gz -C directory/ .
```

### 排除指定目录

```bash
tar --exclude='project/.git' --exclude='project/build' \
    -czvf project.tar.gz project/
```

### 检查压缩包是否可以完整读取

```bash
tar -tzf archive.tar.gz > /dev/null
echo $?
```

返回值为 0 表示命令执行成功。

## 注意事项

- tar 本身用于归档，gzip、bzip2、xz 用于压缩。
- 避免将压缩包输出到正在打包的目录内部。
- 解压到指定目录时，目标目录需要提前创建。
- 嵌入式 Linux 中的 BusyBox tar 可能不支持部分 GNU tar 扩展参数，可通过 `tar --help` 确认。
- 打包设备日志前，应注意可用存储空间以及日志中的敏感信息。
- `-f` 必须紧跟文件名**：写成 `tar -czvf` 没问题，但不能写成 `tar -czfv archive.tar.gz`（这会把 `v` 当成压缩包文件名）。
- **保留路径前缀的风险**：打包时若使用绝对路径（如 `tar -czvf b.tar.gz /etc/nginx`），解压时会默认还原到根目录或触发路径提示，建议先 `cd` 到父目录再打包相对路径。
