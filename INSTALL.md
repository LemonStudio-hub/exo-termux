# EXO 安装指南

## 前置要求

在安装EXO之前，请确保您的Termux环境满足以下要求：

### 系统要求

- **Termux版本**: 最新版本（推荐v0.119.0或更高）
- **Android版本**: Android 7.0或更高
- **架构**: aarch64 (ARM64)
- **存储空间**: 至少3GB可用空间
- **内存**: 建议4GB以上（运行大型模型）

### 依赖包

EXO需要以下Termux包：

```bash
pkg install python libpython openssl
```

## 安装步骤

### 方法1: 使用dpkg安装（推荐）

1. **下载deb包**

   将 `exo_0.1.0_aarch64.deb` 文件传输到您的Android设备。

2. **移动到Termux可访问的位置**

   ```bash
   mv /sdcard/Download/exo_0.1.0_aarch64.deb $HOME/
   ```

3. **安装deb包**

   ```bash
   dpkg -i exo_0.1.0_aarch64.deb
   ```

4. **验证安装**

   ```bash
   which exo
   exo --help
   ```

### 方法2: 使用apt安装（如果有软件源）

如果EXO已添加到Termux软件源：

```bash
pkg update
pkg install exo
```

## 安装后配置

### 1. 环境变量（可选）

您可以通过环境变量自定义EXO行为：

```bash
# 设置模型下载路径
export EXO_MODEL_DIR=$HOME/.exo/models

# 设置日志级别
export EXO_LOG_LEVEL=info

# 设置API端口
export EXO_API_PORT=52415
```

### 2. 创建启动脚本（可选）

创建便捷的启动脚本：

```bash
cat > $HOME/start-exo.sh << 'SCRIPT'
#!/data/data/com.termux/files/usr/bin/bash
set -e

# 设置环境变量
export EXO_API_PORT=52415

# 启动EXO
exo --api-port $EXO_API_PORT
SCRIPT

chmod +x $HOME/start-exo.sh
```

## 验证安装

### 检查版本

```bash
exo --version
```

### 测试运行

```bash
exo --no-worker --api-port 52415
```

在另一个终端中测试API：

```bash
curl http://localhost:52415/
curl http://localhost:52415/models
```

## 卸载

如果需要卸载EXO：

```bash
dpkg -r exo
```

清理残留文件：

```bash
rm -rf $HOME/.exo
rm -rf $HOME/.config/exo
rm -rf $HOME/.local/share/exo
rm -rf $HOME/.cache/exo
```

## 升级

### 从旧版本升级

1. 备份配置和数据：

   ```bash
   cp -r $HOME/.exo $HOME/.exo.backup
   cp -r $HOME/.config/exo $HOME/.config/exo.backup
   ```

2. 卸载旧版本：

   ```bash
   dpkg -r exo
   ```

3. 安装新版本：

   ```bash
   dpkg -i exo_0.1.0_aarch64.deb
   ```

4. 恢复配置（如果需要）：

   ```bash
   cp -r $HOME/.exo.backup/* $HOME/.exo/
   ```

## 常见安装问题

### 问题1: 依赖冲突

**错误信息**:
```
dpkg: dependency problems prevent configuration of exo
```

**解决方案**:
```bash
pkg install -f
dpkg --configure -a
```

### 问题2: 权限错误

**错误信息**:
```
Permission denied
```

**解决方案**:
```bash
chmod +x $PREFIX/bin/exo
```

### 问题3: 存储空间不足

**错误信息**:
```
No space left on device
```

**解决方案**:
- 清理Termux缓存: `pkg clean`
- 删除不需要的文件
- 使用外部存储

### 问题4: Python版本不兼容

**错误信息**:
```
ModuleNotFoundError: No module named 'xxx'
```

**解决方案**:
```bash
pkg install python
pkg install libpython
```

## 安装后文件位置

| 文件/目录 | 位置 | 说明 |
|----------|------|------|
| 可执行文件 | `/data/data/com.termux/files/usr/bin/exo` | 主程序 |
| 库文件 | `/data/data/com.termux/files/usr/lib/exo` | 程序库和依赖 |
| 虚拟环境 | `/data/data/com.termux/files/usr/lib/exo/.venv` | Python虚拟环境 |
| 配置文件 | `$HOME/.config/exo/` | 用户配置 |
| 数据文件 | `$HOME/.local/share/exo/` | 模型数据 |
| 缓存文件 | `$HOME/.cache/exo/` | 临时缓存 |

## 下一步

安装完成后，请参阅：

- [使用指南](./USAGE.md) - 学习如何使用EXO
- [API文档](./API.md) - 了解RESTful API
- [故障排除](./TROUBLESHOOTING.md) - 解决常见问题

## 获取帮助

如果安装过程中遇到问题：

1. 查看本文档的"常见安装问题"部分
2. 访问上游项目: https://github.com/exo-explore/exo/issues
3. 联系打包维护者: lemonhub@163.com

---

**最后更新**: 2026年2月22日
