# Mind Workflow 测试系统

通过 AI 驱动的工作流自动化生成结构化测试文档。

## 📋 项目简介

本项目是一个智能测试辅助工具，能够根据软件需求描述和背景信息，自动生成结构化的测试文档。系统采用思维导图驱动的方式，通过多阶段 AI Agent 协作，从测试项分析、测试点生成到完整测试文档输出，实现测试用例设计的自动化。

## ✨ 核心特性

- 🤖 **AI 驱动**: 基于 LangChain 和 LangGraph 构建的智能工作流
- 📊 **思维导图**: 使用思维导图结构组织测试点和测试逻辑
- 🔄 **多阶段处理**: 包含测试项分析、测试点生成、文档编写等多个阶段
- 📝 **结构化输出**: 生成规范的 Markdown 格式测试文档
- 🎯 **上下文管理**: 智能管理测试过程中的上下文信息
- 📈 **可追踪**: 集成 LangSmith 进行工作流追踪和调试

## 🏗️ 项目结构

```
test_system/
├── readme.md                    # 项目说明文档
├── requirements.txt             # Python 依赖包
├── doc/                         # 文档目录（待完善）
├── flowchart/                   # 流程图
│   ├── 上下文管理过程.drawio    # 上下文管理流程图
│   └── 整体架构.drawio          # 系统整体架构图
├── module-1/                    # 核心模块
│   ├── mind.ipynb              # 主要 Jupyter Notebook
│   └── states/                  # 状态存储目录
│       └── test_item_1/         # 测试项状态文件
└── output/                      # 输出目录
    └── test_document.md         # 生成的测试文档示例
```

## 🚀 快速开始

### 环境要求

- Python 3.8+
- Jupyter Notebook/Lab
- OpenAI API Key（或兼容的 API）

### 安装步骤

1. **克隆项目**
```bash
git clone <repository-url>
cd test_system
```

2. **安装依赖**
```bash
pip install -r requirements.txt
```

3. **配置环境变量**

在项目根目录创建 `.env` 文件，配置以下变量：

```env
# OpenAI API 配置
OPENAI_API_KEY=your_api_key_here
OPENAI_API_BASE=https://api.openai.com/v1
MODEL_NAME=


```

4. **启动 Jupyter Notebook**
```bash
jupyter notebook module-1/mind.ipynb
```

## 📖 使用指南

### 基本使用流程

1. **打开 Notebook**: 启动 `module-1/mind.ipynb`
2. **加载环境变量**: 执行环境变量加载单元格
3. **输入测试项信息**:
   - 测试项名称（将作为思维导图根节点）
   - 软件需求内容（描述被测功能的需求）
   - 背景故事/功能概述（提供测试上下文）
4. **执行工作流**: 运行 LangGraph 工作流单元格
5. **查看结果**: 在 `output/` 目录查看生成的测试文档

### 输入要求

- **测试项名称**: 不能为空，长度 1-100 字符
- **软件需求/背景描述**: 至少 25 个词，内容要充分
- **格式建议**:
  - 使用 Markdown 格式
  - 避免复杂表格
  - 提供清晰的逻辑描述
  - 模型越小，需要的描述越详细

### 输出说明

生成的测试文档包含以下部分：
- 测试概述
- 测试点详解（包含测试工具、方法、数据、验证方案）
- 测试元数据（生成时间、测试项 ID 等）

## 🔧 技术栈

### 核心框架
- **LangChain** (1.0.7): LLM 应用开发框架
- **LangGraph** (1.0.3): 状态图工作流编排
- **LangChain-OpenAI** (1.0.3): OpenAI 模型集成

### 数据处理
- **Pydantic** (2.12.4): 数据验证和序列化
- **LangChain Text Splitters**: 文本分割处理

### 开发工具
- **Jupyter Notebook**: 交互式开发环境
- **Rich**: 终端美化输出
- **python-dotenv**: 环境变量管理

### 可选集成
- **LangSmith**: 工作流追踪和调试
- **Tavily**: 搜索增强（如需要）

## 🎯 工作流架构

系统采用多阶段工作流设计：

1. **输入验证阶段**: 验证测试项信息的完整性和有效性
2. **需求分析阶段**: 分析软件需求，提取关键测试要素
3. **思维导图生成**: 创建测试点的思维导图结构
4. **测试点扩展**: 为每个测试点生成详细的测试方案
5. **文档编写阶段**: 生成最终的结构化测试文档
6. **上下文管理**: 在整个过程中维护和传递上下文信息

详细架构请参考 `flowchart/` 目录中的流程图。






