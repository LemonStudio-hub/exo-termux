# EXO 使用指南

## 快速开始

### 基本使用

安装完成后，只需运行：

```bash
exo
```

这将启动EXO服务，默认监听 `http://localhost:52415`。

### 指定端口

```bash
exo --api-port 8080
```

### 仅启动协调器（无Worker）

```bash
exo --no-worker
```

适用于没有足够资源但网络良好的设备，仅作为协调节点。

## 命令行选项

| 选项 | 说明 | 默认值 |
|------|------|--------|
| `--api-port PORT` | 设置API端口 | 52415 |
| `--no-worker` | 不启动worker组件 | false |
| `--no-api` | 不启动API服务 | false |
| `--no-downloads` | 禁用下载协调器 | false |
| `--offline` | 离线模式 | false |
| `--fast-synch` | 强制MLX FAST_SYNCH开启 | false |
| `--no-fast-synch` | 强制MLX FAST_SYNCH关闭 | false |
| `--quiet` | 静默模式 | false |
| `--verbose` | 详细输出 | false |
| `--force-master` | 强制作为主节点 | false |

## Dashboard 使用

### 访问Dashboard

打开浏览器访问：

```
http://localhost:52415
```

### Dashboard功能

1. **集群视图**
   - 查看所有连接的设备
   - 监控设备资源使用情况
   - 查看网络拓扑

2. **模型管理**
   - 浏览可用模型
   - 下载和管理模型
   - 创建和删除模型实例

3. **聊天界面**
   - 与模型进行对话
   - 查看生成历史
   - 调整生成参数

## 通过API使用

### 1. 列出可用模型

```bash
curl http://localhost:52415/models
```

响应示例：
```json
{
  "object": "list",
  "data": [
    {
      "id": "mlx-community/Llama-3.2-1B-Instruct-4bit",
      "object": "model",
      "created": 1771753565,
      "owned_by": "exo",
      "name": "Llama-3.2-1B-Instruct-4bit",
      "storage_size_megabytes": 696
    }
  ]
}
```

### 2. 预览实例放置

```bash
curl "http://localhost:52415/instance/previews?model_id=Llama-3.2-1B-Instruct-4bit"
```

### 3. 创建模型实例

```bash
curl -X POST http://localhost:52415/instance \
  -H 'Content-Type: application/json' \
  -d '{
    "instance": {
      "model_id": "mlx-community/Llama-3.2-1B-Instruct-4bit",
      "sharding": "Pipeline",
      "instance_meta": "MlxRing"
    }
  }'
```

### 4. 发送聊天请求

```bash
curl -N -X POST http://localhost:52415/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "mlx-community/Llama-3.2-1B-Instruct-4bit",
    "messages": [
      {"role": "user", "content": "你好，请介绍一下你自己"}
    ],
    "stream": true
  }'
```

### 5. 删除实例

```bash
curl -X DELETE http://localhost:52415/instance/YOUR_INSTANCE_ID
```

### 6. 查看集群状态

```bash
curl http://localhost:52415/state
```

## 模型选择指南

### 推荐入门模型

| 模型 | 大小 | 用途 | 推荐内存 |
|------|------|------|----------|
| Llama-3.2-1B-Instruct-4bit | 696MB | 日常对话 | 2GB |
| Qwen3-0.6B-4bit | 327MB | 轻量级任务 | 1.5GB |
| GLM-4.7-Flash-4bit | 18GB | 快速响应 | 4GB |

### 推荐高级模型

| 模型 | 大小 | 用途 | 推荐内存 |
|------|------|------|----------|
| Llama-3.3-70B-Instruct-4bit | 38GB | 复杂推理 | 16GB |
| Qwen3-235B-4bit | 135GB | 深度学习 | 32GB |
| GLM-5 | 1.4TB | 企业应用 | 64GB+ |

## 集群模式

### 单机模式

默认情况下，EXO以单机模式运行：

```bash
exo
```

### 多设备集群

1. **在所有设备上启动EXO**

   设备A：
   ```bash
   exo
   ```

   设备B：
   ```bash
   exo
   ```

   设备会自动发现彼此并组成集群。

2. **通过Dashboard管理集群**

   在任一设备上访问 `http://localhost:52415`，查看集群状态。

3. **选择模型放置策略**

   - **Pipeline**: 模型层分发到不同设备
   - **Tensor**: 模型张量并行
   - **混合**: 结合两种策略

## 性能优化

### 1. 选择合适的量化

- **4bit**: 速度最快，内存占用最小
- **8bit**: 平衡速度和质量
- **bf16**: 最高质量，内存占用最大

### 2. 调整生成参数

```bash
curl -X POST http://localhost:52415/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "mlx-community/Llama-3.2-1B-Instruct-4bit",
    "messages": [{"role": "user", "content": "你好"}],
    "max_tokens": 512,
    "temperature": 0.7,
    "top_p": 0.9
  }'
```

### 3. 使用流式输出

```bash
curl -N -X POST http://localhost:52415/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "mlx-community/Llama-3.2-1B-Instruct-4bit",
    "messages": [{"role": "user", "content": "你好"}],
    "stream": true
  }'
```

## 常见使用场景

### 场景1: 个人助手

```bash
exo
```

在Dashboard中创建Llama-3.2-1B实例，用于日常对话。

### 场景2: 代码助手

```bash
exo
```

创建Qwen3-Coder实例，用于代码生成和调试。

### 场景3: 多设备集群

在多台设备上运行EXO，创建大型模型实例，实现分布式推理。

### 场景4: 离线模式

```bash
exo --offline
```

适用于网络受限环境，使用预下载的模型。

## 故障排查

### EXO无法启动

1. 检查端口是否被占用：
   ```bash
   netstat -tlnp | grep 52415
   ```

2. 查看日志：
   ```bash
   exo --verbose
   ```

### 模型下载失败

1. 检查网络连接
2. 尝试使用 `--offline` 模式
3. 手动下载模型到 `$HOME/.local/share/exo/models/`

### API无响应

1. 检查EXO是否正在运行
2. 验证端口设置
3. 查看防火墙设置

## 高级用法

### 自定义配置

创建配置文件 `$HOME/.config/exo/config.json`：

```json
{
  "api_port": 52415,
  "model_dir": "$HOME/.exo/models",
  "log_level": "info",
  "enable_worker": true,
  "enable_downloads": true
}
```

### 与OpenAI兼容的客户端

由于EXO提供OpenAI兼容的API，您可以使用各种OpenAI客户端：

```bash
# 使用OpenAI CLI
openai api chat.completions.create \
  --model mlx-community/Llama-3.2-1B-Instruct-4bit \
  --messages "Hello"

# 使用Python SDK
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:52415/v1",
    api_key="dummy"
)

response = client.chat.completions.create(
    model="mlx-community/Llama-3.2-1B-Instruct-4bit",
    messages=[{"role": "user", "content": "你好"}]
)
```

## 更多资源

- [API文档](./API.md) - 完整的API参考
- [故障排除](./TROUBLESHOOTING.md) - 常见问题解决方案
- [更新日志](./CHANGELOG.md) - 版本更新历史
- 上游项目: https://github.com/exo-explore/exo

---

**最后更新**: 2026年2月22日
