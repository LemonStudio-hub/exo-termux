# EXO API 文档

EXO 提供RESTful API，兼容OpenAI API格式，允许与各种客户端和工具集成。

## 基本信息

- **Base URL**: `http://localhost:52415`
- **API版本**: v1 (兼容OpenAI API)
- **认证**: 当前版本不需要认证
- **数据格式**: JSON

## 核心端点

### 1. 获取模型列表

**端点**: `GET /models`

**描述**: 获取所有可用的模型列表

**示例请求**:
```bash
curl http://localhost:52415/models
```

**响应示例**:
```json
{
  "object": "list",
  "data": [
    {
      "id": "mlx-community/Llama-3.2-1B-Instruct-4bit",
      "object": "model",
      "created": 1771753565,
      "owned_by": "exo",
      "hugging_face_id": "mlx-community/Llama-3.2-1B-Instruct-4bit",
      "name": "Llama-3.2-1B-Instruct-4bit",
      "description": "",
      "context_length": 0,
      "tags": [],
      "storage_size_megabytes": 696,
      "supports_tensor": true,
      "tasks": ["TextGeneration"],
      "is_custom": false,
      "family": "llama",
      "quantization": "4bit",
      "base_model": "Llama 3.2 1B",
      "capabilities": ["text"]
    }
  ]
}
```

### 2. 预览实例放置

**端点**: `GET /instance/previews`

**描述**: 预览模型在集群中的可能放置方案

**参数**:
- `model_id` (required): 模型ID

**示例请求**:
```bash
curl "http://localhost:52415/instance/previews?model_id=Llama-3.2-1B-Instruct-4bit"
```

**响应示例**:
```json
{
  "previews": [
    {
      "model_id": "mlx-community/Llama-3.2-1B-Instruct-4bit",
      "sharding": "Pipeline",
      "instance_meta": "MlxRing",
      "instance": {
        "instance_id": "uuid",
        "model_id": "mlx-community/Llama-3.2-1B-Instruct-4bit",
        "sharding": "Pipeline",
        "instance_meta": "MlxRing",
        "placement": {
          "local": {
            "layers": [0, 1, 2, 3]
          }
        }
      },
      "memory_delta_by_node": {
        "local": 729808896
      },
      "error": null
    }
  ]
}
```

### 3. 创建实例

**端点**: `POST /instance`

**描述**: 创建一个模型实例

**请求体**:
```json
{
  "instance": {
    "model_id": "mlx-community/Llama-3.2-1B-Instruct-4bit",
    "sharding": "Pipeline",
    "instance_meta": "MlxRing"
  }
}
```

**示例请求**:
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

**响应示例**:
```json
{
  "message": "Command received.",
  "command_id": "e9d1a8ab-...."
}
```

### 4. 删除实例

**端点**: `DELETE /instance/{instance_id}`

**描述**: 删除一个模型实例

**示例请求**:
```bash
curl -X DELETE http://localhost:52415/instance/YOUR_INSTANCE_ID
```

**响应示例**:
```json
{
  "message": "Instance deleted successfully."
}
```

### 5. 获取集群状态

**端点**: `GET /state`

**描述**: 获取集群当前状态

**示例请求**:
```bash
curl http://localhost:52415/state
```

**响应示例**:
```json
{
  "instances": {},
  "runners": {},
  "downloads": {},
  "tasks": {},
  "lastSeen": {},
  "topology": {
    "nodes": [],
    "connections": {}
  },
  "lastEventAppliedIdx": -1,
  "nodeIdentities": {},
  "nodeMemory": {},
  "nodeDisk": {},
  "nodeSystem": {},
  "nodeNetwork": {},
  "nodeThunderbolt": {},
  "nodeThunderboltBridge": {},
  "nodeRdmaCtl": {},
  "thunderboltBridgeCycles": []
}
```

## OpenAI兼容API

### 聊天补全

**端点**: `POST /v1/chat/completions`

**描述**: 生成聊天回复，完全兼容OpenAI API

**请求体**:
```json
{
  "model": "mlx-community/Llama-3.2-1B-Instruct-4bit",
  "messages": [
    {
      "role": "system",
      "content": "你是一个有帮助的助手。"
    },
    {
      "role": "user",
      "content": "你好，请介绍一下你自己。"
    }
  ],
  "temperature": 0.7,
  "top_p": 0.9,
  "max_tokens": 512,
  "stream": false
}
```

**参数说明**:
- `model` (required): 模型ID
- `messages` (required): 消息数组
- `temperature` (optional): 采样温度，范围0-2，默认0.7
- `top_p` (optional): 核采样，范围0-1，默认0.9
- `max_tokens` (optional): 最大生成token数
- `stream` (optional): 是否流式输出，默认false

**非流式响应示例**:
```json
{
  "id": "chatcmpl-abc123",
  "object": "chat.completion",
  "created": 1677652288,
  "model": "mlx-community/Llama-3.2-1B-Instruct-4bit",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "你好！我是一个AI助手，可以帮助你回答问题、提供建议和完成各种任务。"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 20,
    "completion_tokens": 30,
    "total_tokens": 50
  }
}
```

**流式请求**:
```bash
curl -N -X POST http://localhost:52415/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "mlx-community/Llama-3.2-1B-Instruct-4bit",
    "messages": [{"role": "user", "content": "你好"}],
    "stream": true
  }'
```

**流式响应示例**:
```
data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","created":1677652288,"model":"mlx-community/Llama-3.2-1B-Instruct-4bit","choices":[{"index":0,"delta":{"role":"assistant"},"finish_reason":null}]}

data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","created":1677652288,"model":"mlx-community/Llama-3.2-1B-Instruct-4bit","choices":[{"index":0,"delta":{"content":"你好"},"finish_reason":null}]}

data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","created":1677652288,"model":"mlx-community/Llama-3.2-1B-Instruct-4bit","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

## 错误处理

### 错误响应格式

```json
{
  "error": {
    "message": "错误描述",
    "type": "错误类型",
    "param": null,
    "code": "错误代码"
  }
}
```

### 常见错误代码

| 代码 | 说明 |
|------|------|
| 400 | 请求参数错误 |
| 404 | 资源未找到 |
| 500 | 服务器内部错误 |

### 错误示例

```json
{
  "error": {
    "message": "Model not found: unknown-model",
    "type": "invalid_request_error",
    "param": "model",
    "code": "model_not_found"
  }
}
```

## Python客户端示例

### 使用requests库

```python
import requests

API_BASE = "http://localhost:52415"

# 获取模型列表
response = requests.get(f"{API_BASE}/models")
models = response.json()
print(f"可用模型: {len(models['data'])} 个")

# 创建聊天请求
chat_response = requests.post(
    f"{API_BASE}/v1/chat/completions",
    json={
        "model": "mlx-community/Llama-3.2-1B-Instruct-4bit",
        "messages": [{"role": "user", "content": "你好"}],
        "max_tokens": 100
    }
)
result = chat_response.json()
print(result['choices'][0]['message']['content'])
```

### 使用OpenAI SDK

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:52415/v1",
    api_key="dummy"  # EXO不需要认证
)

response = client.chat.completions.create(
    model="mlx-community/Llama-3.2-1B-Instruct-4bit",
    messages=[
        {"role": "system", "content": "你是一个有帮助的助手。"},
        {"role": "user", "content": "你好"}
    ],
    max_tokens=100
)

print(response.choices[0].message.content)
```

## cURL示例

### 基本聊天

```bash
curl -X POST http://localhost:52415/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "mlx-community/Llama-3.2-1B-Instruct-4bit",
    "messages": [{"role": "user", "content": "你好"}]
  }'
```

### 流式输出

```bash
curl -N -X POST http://localhost:52415/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "mlx-community/Llama-3.2-1B-Instruct-4bit",
    "messages": [{"role": "user", "content": "讲一个笑话"}],
    "stream": true
  }'
```

### 获取模型列表

```bash
curl http://localhost:52415/models | jq
```

## WebSocket支持

EXO API支持流式输出的另一种方式是通过WebSocket。

**端点**: `ws://localhost:52415/v1/chat/completions`

**WebSocket消息格式**:
```json
{
  "model": "mlx-community/Llama-3.2-1B-Instruct-4bit",
  "messages": [{"role": "user", "content": "你好"}],
  "stream": true
}
```

## 限制和注意事项

1. **并发限制**: 当前版本对并发请求有限制
2. **模型大小**: 大型模型需要足够的内存
3. **网络延迟**: 分布式场景下可能影响响应速度
4. **Token限制**: 不同模型有不同的上下文长度限制

## 测试API

使用内置的测试工具：

```bash
# 测试模型列表
curl http://localhost:52415/models

# 测试简单对话
curl -X POST http://localhost:52415/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "mlx-community/Llama-3.2-1B-Instruct-4bit",
    "messages": [{"role": "user", "content": "测试"}]
  }'
```

## 更多信息

- [使用指南](./USAGE.md) - 更多使用示例
- [故障排除](./TROUBLESHOOTING.md) - API问题解决方案
- 上游项目: https://github.com/exo-explore/exo

---

**最后更新**: 2026年2月22日
