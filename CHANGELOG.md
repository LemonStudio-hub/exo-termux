# EXO 更新日志

所有重要的项目变更都将记录在此文件中。

## [0.1.0] - 2026-02-22

### 首次发布 (Termux ARM64)

这是EXO在Termux平台的首次打包发布。

#### 新增功能

- **完整的Python虚拟环境**: 包含所有必要的Python依赖
- **预构建Dashboard**: 开箱即用的Web管理界面
- **Rust绑定**: 预编译的Rust扩展，无需编译
- **60+预配置模型**: 包括Llama、Qwen、GLM、DeepSeek、Kimi、MiniMax等系列
- **OpenAI兼容API**: 支持标准OpenAI客户端库
- **自动设备发现**: 多设备自动组网功能
- **拓扑感知**: 智能模型分配策略
- **流式输出支持**: 实时token生成

#### 包含的Python依赖

- aiohttp, fastapi, pydantic, loguru
- mlx-cpu, mlx-lm (CPU版本)
- transformers, tokenizers, huggingface-hub
- rustworkx, numpy, pillow
- openai-harmony, tiktoken
- 以及其他必要的依赖

#### 文档

- 完整的安装指南
- 详细的使用说明
- API参考文档
- 故障排除指南
- 更新日志

#### 系统要求

- Termux (Android)
- aarch64 (ARM64) 架构
- Python 3.13+
- 至少3GB存储空间
- 建议4GB以上内存

#### 已知限制

- **GPU支持**: Linux版本仅支持CPU，GPU支持正在开发中
- **mflux依赖**: 图像生成功能依赖未包含（不影响核心功能）
- **并发限制**: 对并发请求数有限制
- **模型大小**: 大型模型(>100GB)需要大量内存

#### 打包信息

- 包大小: 1.3GB
- 安装大小: 2.9GB
- 架构: aarch64
- 许可证: Apache 2.0

#### 贡献者

- 上游项目: exo-explore/exo
- 打包维护: lemonhub@163.com

---

## 版本历史

此版本为首次发布，暂无历史版本。

## 发布计划

### 未来版本 (0.2.0)

计划包含的改进：

- **GPU支持**: 为Linux添加GPU加速支持
- **性能优化**: 提升推理速度
- **更多模型**: 添加新的模型支持
- **mflux支持**: 完整的图像生成功能
- **改进的并发**: 更好的并发请求处理
- **增强的文档**: 更多的使用示例和教程

### 长期计划

- **移动端优化**: 针对移动设备的特定优化
- **离线模式增强**: 改进的离线功能
- **自定义模型**: 支持用户自定义模型
- **分布式改进**: 更好的多设备协同

## 升级指南

从0.1.0升级到未来版本时，请参考：

1. 备份当前配置和数据
2. 卸载旧版本
3. 安装新版本
4. 恢复配置（如需要）

## 贡献

欢迎贡献！请查看：

- [贡献指南](https://github.com/exo-explore/exo/blob/master/CONTRIBUTING.md)
- [问题反馈](https://github.com/exo-explore/exo/issues)

## 许可证

本打包版本遵循Apache 2.0许可证。

## 联系方式

- **打包维护**: lemonhub@163.com
- **上游项目**: https://github.com/exo-explore/exo
- **Discord**: https://discord.gg/TJ4P57arEm
- **X (Twitter)**: https://x.com/exolabs

---

**发布日期**: 2026年2月22日  
**构建环境**: Debian GNU/Linux 13 (trixie) - PRoot  
**Python版本**: 3.13.5  
**目标平台**: Termux Android (aarch64)
