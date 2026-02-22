# EXO 故障排除指南

本文档提供了常见问题的解决方案和调试技巧。

## 安装问题

### 问题1: dpkg安装失败

**症状**:
```
dpkg: error processing package exo
```

**可能原因**:
- 依赖包未安装
- 包文件损坏
- 存储空间不足

**解决方案**:
```bash
# 检查依赖
pkg install python libpython openssl

# 修复损坏的包
dpkg --configure -a

# 检查磁盘空间
df -h

# 重新安装
dpkg -i exo_0.1.0_aarch64.deb
```

### 问题2: 权限错误

**症状**:
```
Permission denied: '/data/data/com.termux/files/usr/bin/exo'
```

**解决方案**:
```bash
chmod +x /data/data/com.termux/files/usr/bin/exo
```

### 问题3: Python模块缺失

**症状**:
```
ModuleNotFoundError: No module named 'xxx'
```

**解决方案**:
```bash
# 重新安装Python
pkg install python libpython

# 验证Python版本
python --version
```

## 启动问题

### 问题4: EXO无法启动

**症状**:
```bash
$ exo
Error: EXO failed to start
```

**诊断步骤**:
```bash
# 查看详细错误信息
exo --verbose

# 检查Python环境
python -c "import exo_pyo3_bindings"

# 检查虚拟环境
ls -la /data/data/com.termux/files/usr/lib/exo/.venv/bin/exo
```

**解决方案**:
```bash
# 重新安装
dpkg -r exo
dpkg -i exo_0.1.0_aarch64.deb
```

### 问题5: 端口被占用

**症状**:
```
Error: Port 52415 is already in use
```

**解决方案**:
```bash
# 查找占用端口的进程
netstat -tlnp | grep 52415

# 使用其他端口
exo --api-port 8080

# 或停止占用端口的进程
pkill -f exo
```

### 问题6: 内存不足

**症状**:
```
MemoryError: Unable to allocate memory
```

**解决方案**:
```bash
# 使用较小的模型
# 检查可用内存
free -h

# 关闭其他应用
# 或使用 --no-worker 模式
exo --no-worker
```

## 运行时问题

### 问题7: Dashboard无法访问

**症状**:
```
Connection refused to http://localhost:52415
```

**诊断步骤**:
```bash
# 检查EXO是否运行
ps aux | grep exo

# 测试API
curl http://localhost:52415/

# 检查防火墙
```

**解决方案**:
```bash
# 确保EXO正在运行
exo

# 检查网络设置
ip addr show

# 如果需要，重新启动
exo --api-port 52415
```

### 问题8: 模型下载失败

**症状**:
```
Error: Failed to download model
```

**可能原因**:
- 网络连接问题
- 存储空间不足
- HuggingFace访问限制

**解决方案**:
```bash
# 检查网络连接
ping huggingface.co

# 检查存储空间
df -h

# 使用离线模式
exo --offline

# 手动下载模型
# 将模型文件放到 $HOME/.local/share/exo/models/
```

### 问题9: 模型加载慢

**症状**:
模型加载时间过长

**解决方案**:
```bash
# 使用较小的模型
# 选择4bit量化版本

# 检查磁盘IO
iostat

# 确保SSD或快速存储
```

### 问题10: API无响应

**症状**:
```bash
curl http://localhost:52415/v1/chat/completions
# 没有响应或超时
```

**诊断步骤**:
```bash
# 检查EXO日志
exo --verbose

# 测试基本端点
curl http://localhost:52415/

# 检查模型是否已加载
curl http://localhost:52415/state
```

**解决方案**:
```bash
# 确保实例已创建
# 查看实例状态
curl http://localhost:52415/state

# 重新启动EXO
pkill exo
exo
```

## 性能问题

### 问题11: 生成速度慢

**症状**:
token生成速度慢

**解决方案**:
```bash
# 使用更小的模型
# 使用4bit量化
# 增加batch size（如果支持）

# 检查系统资源
htop

# 确保没有其他资源密集型进程
```

### 问题12: 内存使用过高

**症状**:
内存占用持续增长

**解决方案**:
```bash
# 删除不需要的实例
curl -X DELETE http://localhost:52415/instance/YOUR_INSTANCE_ID

# 清理缓存
rm -rf $HOME/.cache/exo/*

# 使用更小的模型
```

### 问题13: CPU使用率100%

**症状**:
CPU持续满载

**解决方案**:
```bash
# 检查运行的实例
curl http://localhost:52415/state

# 减少并发请求
# 使用较小的模型
# 考虑集群模式
```

## 集群问题

### 问题14: 设备无法发现

**症状**:
多台设备运行EXO但无法互相发现

**诊断步骤**:
```bash
# 检查网络连接
ping <other-device-ip>

# 检查防火墙
# 确保端口52415开放

# 查看拓扑信息
curl http://localhost:52415/state | grep topology
```

**解决方案**:
```bash
# 确保所有设备在同一网络
# 检查网络配置
# 使用相同版本的EXO

# 查看日志
exo --verbose
```

### 问题15: 分布式推理失败

**症状**:
集群模式下实例创建失败

**解决方案**:
```bash
# 检查所有设备的资源
# 确保有足够的内存

# 查看放置预览
curl "http://localhost:52415/instance/previews?model_id=YOUR_MODEL"

# 尝试不同的放置策略
# Pipeline vs Tensor
```

## 错误代码参考

| 错误代码 | 说明 | 解决方案 |
|---------|------|----------|
| E001 | 模型未找到 | 检查模型ID是否正确 |
| E002 | 内存不足 | 使用更小的模型或增加内存 |
| E003 | 实例已存在 | 删除现有实例或使用不同ID |
| E004 | 网络错误 | 检查网络连接 |
| E005 | 依赖缺失 | 重新安装deb包 |

## 调试技巧

### 启用详细日志

```bash
exo --verbose
```

### 检查日志文件

```bash
# 查看应用日志
cat $HOME/.config/exo/logs/*.log

# 查看系统日志
journalctl -xe
```

### 测试Python环境

```bash
# 测试Python导入
python -c "import exo; import exo_pyo3_bindings; import mlx"

# 测试MLX
python -c "import mlx; print(mlx.__version__)"
```

### 检查文件权限

```bash
# 检查EXO目录权限
ls -la /data/data/com.termux/files/usr/lib/exo

# 检查可执行权限
ls -la /data/data/com.termux/files/usr/bin/exo
```

## 常用调试命令

```bash
# 查看进程状态
ps aux | grep exo

# 查看端口监听
netstat -tlnp | grep 52415

# 查看内存使用
free -h

# 查看磁盘使用
df -h

# 查看网络连接
netstat -an | grep 52415

# 测试API连通性
curl -v http://localhost:52415/

# 查看集群状态
curl http://localhost:52415/state | python -m json.tool
```

## 获取帮助

### 文档资源

- [安装指南](./INSTALL.md)
- [使用指南](./USAGE.md)
- [API文档](./API.md)

### 社区支持

- 上游项目: https://github.com/exo-explore/exo
- Issue跟踪: https://github.com/exo-explore/exo/issues
- 打包维护者: lemonhub@163.com

### 收集诊断信息

如果问题持续存在，请收集以下信息：

```bash
# 系统信息
uname -a
cat /etc/os-release

# Termux信息
pkg list-installed

# EXO信息
exo --version

# 日志
tar -czf exo-debug.tar.gz $HOME/.config/exo/ $HOME/.local/share/exo/ $HOME/.cache/exo/
```

## 重置EXO

如果所有其他方法都失败，可以完全重置EXO：

```bash
# 1. 停止EXO
pkill -f exo

# 2. 卸载包
dpkg -r exo

# 3. 清理配置
rm -rf $HOME/.exo
rm -rf $HOME/.config/exo
rm -rf $HOME/.local/share/exo
rm -rf $HOME/.cache/exo

# 4. 重新安装
dpkg -i exo_0.1.0_aarch64.deb
```

## 已知问题

### 当前版本限制

1. **GPU支持**: Linux版本仅支持CPU，GPU支持正在开发中
2. **并发限制**: 对并发请求数有限制
3. **模型兼容性**: 部分模型可能存在兼容性问题
4. **内存管理**: 大型模型可能需要手动调整内存设置

### 即将修复

- GPU支持改进
- 更好的内存管理
- 增强的并发处理
- 更多的模型优化

---

**最后更新**: 2026年2月22日
