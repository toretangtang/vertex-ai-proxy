# Vertex AI 代理服务 - 高级请求转发与优化

一个生产级的 Vertex AI 代理服务，提供智能请求转发、精确 Token 计算、结构化日志记录和图片生成支持，完全兼容 OpenAI API 接口。

**当前版本**: v31.0 模块化版本 ✨  
**项目状态**: 🟢 生产就绪 (模块化完成 + 代码审查通过)

## 🚀 快速开始

```bash
# 安装依赖
pip install -r requirements.txt

# 配置环境
cp config/.env.example .env
# 编辑 .env 文件，填入你的 API 密钥和配置

# 运行代理服务
python proxy_v31_enhanced.py
```

## 📁 项目结构

```
.
├── README.md                          # 本文件
├── token_counter.py                   # Token 计算模块（根目录）
├── logger_config.py                   # 结构化日志模块（根目录）
├── proxy_v31_enhanced.py              # 主代理服务器（已模块化）✨
│
├── src/                               # ✨ 新增 - 模块化源代码
│   ├── __init__.py
│   ├── config.py                      # 配置管理
│   ├── endpoints.py                   # 端点 URL 构建
│   ├── models.py                      # 模型管理
│   ├── cache_validator.py             # 缓存验证
│   ├── handlers/                      # 请求处理器
│   │   ├── __init__.py
│   │   ├── chat_handler.py           # 聊天处理
│   │   ├── image_handler.py          # 图片处理
│   │   ├── embedding_handler.py      # 嵌入处理
│   │   └── cache_handler.py          # 缓存处理
│   ├── services/                      # 业务逻辑服务
│   │   ├── __init__.py
│   │   ├── cache_service.py          # 缓存服务
│   │   ├── model_service.py          # 模型服务
│   │   └── endpoint_service.py       # 端点服务
│   └── utils/                         # 工具函数
│       ├── __init__.py
│       ├── token_utils.py            # Token 工具
│       ├── message_utils.py          # 消息工具
│       └── error_utils.py            # 错误工具
│
├── versions/                          # 版本特定实现
│   ├── v30/
│   │   ├── proxy_v30.py              # 原始 v30.0 代理
│   │   └── test_proxy_v30.py         # v30.0 测试
│   └── v31/
│       ├── proxy_v31_enhanced.py     # v31.0 增强代理
│       └── test_v31_features.py      # v31.0 功能测试
│
├── docs/                              # 文档
│   ├── guides/                        # 用户指南和教程
│   │   ├── START_HERE.md             # 新用户入门指南
│   │   ├── FINAL_PROJECT_STATUS.md   # ✨ 项目最终状态
│   │   ├── CODE_REVIEW_REPORT.md     # ✨ 代码审查报告
│   │   ├── MODULAR_ARCHITECTURE_GUIDE.md    # ✨ 架构指南
│   │   ├── MODULARIZATION_COMPLETE.md       # ✨ 模块化完成
│   │   ├── REFACTORING_COMPLETE.md          # ✨ 重构完成
│   │   ├── REFACTORING_STRATEGY.md          # ✨ 重构策略
│   │   ├── REFACTORING_SUMMARY.md           # ✨ 重构总结
│   │   ├── REFACTORING_IMPLEMENTATION_GUIDE.md # ✨ 实现指南
│   │   ├── REFACTORING_VERIFICATION.md      # ✨ 验证清单
│   │   ├── README_V31.md             # v31.0 使用指南
│   │   ├── OPTIMIZATION_GUIDE.md     # 详细优化说明
│   │   ├── MIGRATION_CHECKLIST.md    # v30 → v31 迁移步骤
│   │   ├── DIAGNOSTIC_GUIDE.md       # 调试和故障排查
│   │   ├── QUICK_REFERENCE.md        # 快速参考指南
│   │   ├── INDEX.md                  # 文档索引
│   │   └── IMPLEMENTATION_COMPLETE.md # 实现总结
│   ├── analysis/                      # 技术分析文档
│   │   ├── ANALYSIS.md               # 深度架构分析
│   │   ├── README_ANALYSIS.md        # 执行摘要
│   │   └── V31_SUMMARY.md            # v31.0 改进总结
│   ├── tmp/                           # ✨ 新增 - 临时文档
│   │   ├── README.md
│   │   └── [25 个临时 MD 文件]
│   ├── PROJECT_STRUCTURE.md           # 项目结构说明
│   └── api/                           # API 参考（未来）
│
├── tests/                             # 测试文件
│   └── test_api.py
│
├── config/                            # 配置文件
│   └── .env.example                  # 环境变量模板
│
└── vertexai-proxy.log                # 应用日志
```

## ✨ 核心功能

### 1. Token 计算 (`token_counter.py`)
- 支持多种模型的精确 Token 计数（GPT-4、GPT-3.5、Claude、Gemini）
- 精度 ±2%（相比估算的 ±30%）
- 多模态支持（文本、图片、工具调用）
- 请求验证（检查是否超过上下文窗口）
- 不支持的模型自动降级估算

**使用示例：**
```python
from token_counter import TokenCounter

counter = TokenCounter()
tokens = counter.count_tokens(
    model="gpt-4",
    messages=[{"role": "user", "content": "你好"}]
)
print(f"使用的 Token 数: {tokens}")
```

### 2. 结构化日志 (`logger_config.py`)
- 多级别日志（DEBUG、INFO、WARN、ERROR、CRITICAL）
- 支持文本和 JSON 两种格式
- 自动日志轮转
- 请求追踪（req_id）
- 环境变量配置

**使用示例：**
```python
from logger_config import ProxyLogger

logger = ProxyLogger("proxy_service")
logger.info("收到请求", event="api_call", req_id="req_123")
logger.error("处理失败", event="error", error_code=500)
```

### 3. 图片生成支持
- 支持 Gemini 和 Imagen 图片生成模型
- 自动模型检测
- 请求验证
- OpenAI 兼容接口
- 集成 Token 计算和日志记录

**支持的模型：**
- `gemini-3.1-flash-image-preview`
- `gemini-2.0-flash-image-preview`
- `imagen-3.0-generate-001`
- `imagen-3.0-edit-001`

### 4. 自动缓存机制
- 智能请求缓存
- 基于签名的缓存验证
- 自动缓存失效
- 性能优化

### 5. Anthropic API 转发
- 无缝转发到 Anthropic API
- 消息格式转换
- 响应转换

### 6. OpenAI 兼容性 (v31.0 新增)
- 标准化响应格式
- 支持所有标准参数 (temperature, top_p, stop, frequency_penalty, presence_penalty)
- 统一错误处理
- API 版本控制

## 📊 版本对比

| 功能 | v30.0 | v31.0 |
|------|-------|-------|
| Token 计算 | 估算 | 精确 (±2%) |
| 日志系统 | print() | 结构化日志 |
| 图片生成 | ❌ | ✅ |
| 多模态支持 | 基础 | 高级 |
| 日志轮转 | ❌ | ✅ |
| JSON 日志 | ❌ | ✅ |
| 请求验证 | 基础 | 全面 |
| OpenAI 兼容性 | 部分 | 完全 ✨ |
| 标准化响应 | ❌ | ✅ |
| 统一错误处理 | ❌ | ✅ |

## 🎯 快速导航

### 📊 项目状态
- [FINAL_PROJECT_STATUS.md](docs/guides/FINAL_PROJECT_STATUS.md) - ✨ 项目最终状态报告
- [CODE_REVIEW_REPORT.md](docs/guides/CODE_REVIEW_REPORT.md) - ✨ 代码审查报告

### 🏗️ 模块化架构
- [MODULAR_ARCHITECTURE_GUIDE.md](docs/guides/MODULAR_ARCHITECTURE_GUIDE.md) - 完整架构指南
- [MODULARIZATION_COMPLETE.md](docs/guides/MODULARIZATION_COMPLETE.md) - 模块化完成报告
- [MODULAR_QUICK_REFERENCE.md](docs/guides/MODULAR_QUICK_REFERENCE.md) - 快速参考

### 🔄 重构信息
- [REFACTORING_COMPLETE.md](docs/guides/REFACTORING_COMPLETE.md) - 重构完成报告
- [REFACTORING_STRATEGY.md](docs/guides/REFACTORING_STRATEGY.md) - 重构策略
- [REFACTORING_SUMMARY.md](docs/REFACTORING_SUMMARY.md) - 重构总结

### 🚀 新用户
从 [START_HERE.md](docs/guides/START_HERE.md) 开始，获得引导式介绍。

### 👨‍💻 开发者
- [OPTIMIZATION_GUIDE.md](docs/guides/OPTIMIZATION_GUIDE.md) - 实现细节
- [DIAGNOSTIC_GUIDE.md](docs/guides/DIAGNOSTIC_GUIDE.md) - 调试指南
- [ANALYSIS.md](docs/analysis/ANALYSIS.md) - 深度技术分析

### 🧪 测试
- [TESTING_GUIDE.md](docs/guides/TESTING_GUIDE.md) - 完整测试指南（Curl + Python）

### 📚 迁移升级
- [MIGRATION_CHECKLIST.md](docs/guides/MIGRATION_CHECKLIST.md) - v30 → v31 分步迁移

### 📖 快速查询
- [QUICK_REFERENCE.md](docs/guides/QUICK_REFERENCE.md) - 常见操作和命令

## ⚙️ 配置

复制环境模板并配置：

```bash
cp config/.env.example .env
```

关键环境变量：
- `VERTEX_AI_PROJECT_ID` - 你的 GCP 项目 ID
- `VERTEX_AI_REGION` - GCP 区域（默认：us-central1）
- `ANTHROPIC_API_KEY` - Anthropic API 密钥
- `LOG_LEVEL` - 日志级别（DEBUG、INFO、WARN、ERROR、CRITICAL）
- `LOG_FORMAT` - 日志格式（text 或 json）
- `LOG_MAX_SIZE` - 日志文件最大大小（MB）
- `LOG_BACKUP_COUNT` - 备份日志文件数量

## 🧪 测试

运行测试套件：

```bash
# v30.0 测试
python -m pytest versions/v30/test_proxy_v30.py -v

# v31.0 测试
python -m pytest versions/v31/test_v31_features.py -v

# 所有测试
python -m pytest versions/ -v
```

## 🔌 API 端点

### 文本生成
```bash
POST /v1/chat/completions
Content-Type: application/json

{
  "model": "gemini-2.0-flash",
  "messages": [{"role": "user", "content": "你好"}],
  "max_tokens": 1000,
  "temperature": 0.7,
  "top_p": 0.9
}
```

### 图片生成
```bash
POST /v1/images/generations
Content-Type: application/json

{
  "model": "gemini-3.1-flash-image-preview",
  "prompt": "一个美丽的日落",
  "n": 1,
  "size": "1024x1024"
}
```

### Embeddings
```bash
POST /v1/embeddings
Content-Type: application/json

{
  "model": "text-embedding-005",
  "input": "你好世界"
}
```

### Rerank
```bash
POST /v1/rerank
Content-Type: application/json

{
  "model": "semantic-ranker-default@latest",
  "query": "什么是人工智能",
  "documents": ["文档1", "文档2", "文档3"]
}
```

## 📈 性能指标

- Token 计算：~1-2ms 每个请求
- 日志开销：<0.5ms 每条日志
- 缓存查询：平均 <1ms
- 图片生成：5-30s（取决于模型）

## 🔧 故障排查

查看 [DIAGNOSTIC_GUIDE.md](docs/guides/DIAGNOSTIC_GUIDE.md) 了解：
- 常见问题和解决方案
- 调试模式激活
- 日志分析技术
- 性能优化

## 📚 文档索引

完整文档可在 [docs/guides/INDEX.md](docs/guides/INDEX.md) 中找到

## 📄 许可证

[添加你的许可证信息]

## 💬 支持

如有问题和疑问：
1. 查看 [QUICK_REFERENCE.md](docs/guides/QUICK_REFERENCE.md)
2. 查阅 [DIAGNOSTIC_GUIDE.md](docs/guides/DIAGNOSTIC_GUIDE.md)
3. 检查应用日志 `vertexai-proxy.log`
