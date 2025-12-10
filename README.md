# ArXiv爬虫和问答系统使用指南

## 🚀 功能概述

这是一个完整的ArXiv论文处理工具链，包含三个主要功能：
1. **📚 爬取** - 从ArXiv获取论文信息
2. **🌐 翻译** - 将英文摘要翻译为中文
3. **💬 问答** - 基于论文内容进行智能问答

## 📦 安装依赖

```bash
pip install openai requests python-dotenv aiohttp tqdm
```

或者使用 requirements.txt：
```bash
pip install -r requirements.txt
```

## ⚙️ 配置方式

本项目支持两种配置方式：

### 方式1: 使用 API 模式（推荐）

1. 复制配置文件模板：
```bash
cp .env.example .env
```

2. 编辑 `.env` 文件，填写 API 配置：
```bash
# API 配置
API_KEY=your-api-key-here
API_BASE_URL=your-base-url-here
API_MODEL=gpt-5-mini
```

3. 运行命令时**无需**指定 `--port` 和 `--translate_llm` 参数：
```bash
python main.py \
    --abstract-keywords "LLM" "agent" "reinforcement learning" \
    --start-date 20251001 \
    --end-date 20251209 \
    --max-results 100 \
    --output mm-agent/papers.json
```

### 方式2: 使用本地 Serve 模式

如果您使用本地部署的 vLLM 服务，可以通过命令行参数指定：

```bash
python main.py \
    --abstract-keywords "LLM" "agent" \
    --start-date 20251001 \
    --end-date 20251125 \
    --max-results 100 \
    --output deepresearch/papers.json \
    --translate_llm "Qwen/Qwen3-8B" \
    --port 10000 \
    --batchsize 5
```

或者在 `.env` 文件中配置默认值：
```bash
# 本地 Serve 配置
LOCAL_PORT=10000
LOCAL_HOST=0.0.0.0
LOCAL_MODEL=Qwen/Qwen3-8B
```

## 🎯 完整使用流程

### 使用 API 模式（推荐）

1. 配置 `.env` 文件（参考上面的配置方式）
2. 运行完整流程：
```bash
python main.py \
    --abstract-keywords "LLM" "agent" "search" "deep" \
    --start-date 20251001 \
    --end-date 20251125 \
    --max-results 100 \
    --output deepresearch/papers.json
```

### 使用本地 Serve 模式

```bash
python main.py \
    --abstract-keywords "LLM" "agent" "search" "deep" \
    --start-date 20251001 \
    --end-date 20251125 \
    --max-results 100 \
    --output deepresearch/papers.json \
    --translate_llm "Qwen/Qwen3-8B" \
    --port 10000 \
    --batchsize 5
```

这个命令会：
1. 🔍 爬取包含关键词的论文
2. 🌐 翻译所有摘要为中文
3. 💬 启动问答模式

### 分步执行

#### 1. 只爬取论文
```bash
python crawl.py \
    --categories cs.AI \
    --abstract-keywords "machine learning" \
    --max-results 50 \
    --output papers.json
```

#### 2. 只翻译已有文件

**使用 API 模式：**
```bash
# 确保 .env 已配置
python translate.py --output papers.json
```

**使用本地 Serve 模式：**
```bash
python translate.py \
    --output papers.json \
    --translate_llm "Qwen/Qwen3-32B" \
    --port 10006 \
    --batchsize 5
```

#### 3. 只启动问答

**使用 API 模式：**
```bash
python chat.py --output mm-agent/papers.json
```

或者：
```bash
python main.py --chat_file multi-turn-rag/papers.json
```

**使用本地 Serve 模式：**
```bash
python chat.py \
    --output multi-turn-rag/papers.json \
    --translate_llm "Qwen/Qwen3-32B" \
    --port 10006
```

或者：
```bash
python main.py \
    --chat_file multi-turn-rag/papers.json \
    --translate_llm "Qwen/Qwen3-8B" \
    --port 10000
```

## 🔧 配置参数说明

### API 模式参数（.env 文件）
- `API_KEY`: API 密钥（如 OpenAI API Key）
- `API_BASE_URL`: API 基础 URL（如 https://api.openai.com/v1）
- `API_MODEL`: 模型名称（如 gpt-4, gpt-3.5-turbo）

### 本地 Serve 默认值（.env 文件）
- `LOCAL_PORT`: 本地服务端口（默认: 10000）
- `LOCAL_HOST`: 本地服务地址（默认: 0.0.0.0）
- `LOCAL_MODEL`: 本地模型名称（默认: Qwen/Qwen3-8B）

### 聊天配置参数（.env 文件）
- `CHAT_HISTORY_ROUNDS`: 对话历史保留轮数（默认: 6，每轮包含一个用户消息和一个助手回复）
- `CHAT_MAX_TOKENS`: AI回复的最大输出token数（默认: 4096）
- `CHAT_TEMPERATURE`: 对话温度参数（默认: 0.7，范围0.0-2.0，越高越随机）

### 爬取参数（命令行）
- `--categories`: 学科分类 (如 cs.AI, cs.LG)
- `--abstract-keywords`: 摘要关键词 (AND关系)
- `--keywords-any`: 可选关键词 (OR关系)
- `--start-date` / `--end-date`: 时间范围
- `--max-results`: 最大爬取数量

### 翻译参数（命令行，仅本地模式需要）
- `--translate_llm`: 翻译模型名称
- `--port`: LLM服务端口
- `--batchsize`: 翻译并发数

### 问答参数
- 自动使用 .env 配置或命令行参数
- 自动读取 `--output` 或 `--chat_file` 指定的JSON文件

## 🎨 输出格式

### JSON文件结构
```json
[
  {
    "arxiv_id": "2507.21836v1",
    "title": "论文标题",
    "abstract": "英文摘要...",
    "abstract_cn": "中文摘要...",
    "authors": ["作者1", "作者2"],
    "published": "2025-07-29T14:12:28Z",
    "categories": ["cs.CL"],
    "pdf_url": "PDF链接",
    "page_url": "页面链接"
  }
]
```

## 🚨 注意事项

1. **配置优先级**: 
   - `.env` 文件中的 API 配置优先级最高
   - 如果 `.env` 中配置了 `API_KEY` 和 `API_BASE_URL`，将自动使用 API 模式
   - 命令行参数可以覆盖 `.env` 中的本地配置
   
2. **API vs 本地模式选择**:
   - API 模式：适合使用 OpenAI、Claude 等云服务
   - 本地模式：适合使用自己部署的 vLLM/SGLang 等服务
   
3. **网络连接**: 爬取功能需要访问ArXiv API，**ArXiv API只能访问abstract和title**

4. **文件路径**: 建议使用相对路径或确保目录存在

5. **并发控制**: 合理设置`batchsize`避免API限制

6. **退出问答**: 输入`quit`、`exit`或`退出`结束对话

7. **环境变量**: 不要将 `.env` 文件提交到版本控制系统

## 📝 配置示例

### .env 文件示例（OpenAI）
```bash
API_KEY=sk-proj-xxxxxxxxxxxxx
API_BASE_URL=https://api.openai.com/v1
API_MODEL=gpt-4-turbo-preview
```

### .env 文件示例（Azure OpenAI）
```bash
API_KEY=your-azure-key
API_BASE_URL=https://your-resource.openai.azure.com/openai/deployments/your-deployment
API_MODEL=gpt-4
```

### .env 文件示例（本地默认值）
```bash
# 不填写 API 配置，使用本地模式
LOCAL_PORT=10000
LOCAL_MODEL=Qwen/Qwen3-8B

# 聊天配置（可选）
CHAT_HISTORY_ROUNDS=6
CHAT_MAX_TOKENS=4096
CHAT_TEMPERATURE=0.7
```

Happy researching! 🎓✨
