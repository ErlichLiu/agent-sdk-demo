# KYC Demo - Claude Agent SDK

一个使用 Claude Agent SDK 构建的 KYC（Know Your Customer）文档处理演示项目。

## 项目说明

本项目展示如何使用 Anthropic 的 Claude Agent SDK 来构建一个自动化的 KYC 文档处理系统。

## 功能特点

- 自动化文档处理
- 文件读取和分析
- 内容搜索和提取
- 可扩展的工具系统

## 安装依赖

使用 `uv` 安装依赖（推荐）：

```bash
# 同步安装所有依赖
uv sync

# 或者使用 pip install
uv pip install -e .
```

> 如果还没有安装 uv，请参考：https://docs.astral.sh/uv/getting-started/installation/

## 配置

1. 复制环境变量配置文件：

```bash
cp .env.example .env
```

2. 编辑 `.env` 文件，添加你的 Anthropic API Key：

```env
ANTHROPIC_API_KEY=your_api_key_here
```

获取 API Key：https://console.anthropic.com/settings/keys

## 使用方法

### 方式一：交互式 CLI（推荐）

运行交互式命令行工具：

```bash
# 使用 uv run（推荐）
uv run python kyc_cli.py

# 或者激活虚拟环境后运行
source .venv/bin/activate
python kyc_cli.py
```

CLI 功能特点：
- 🎨 美观的终端界面（使用 Rich 库）
- 💬 多轮对话支持
- 📋 内置命令（/help, /list, /status 等）
- 🤖 自动调用 Agent 处理复杂问题

### 方式二：基础示例

运行简单的示例代码：

```bash
uv run python agent_demo.py
```

## 项目结构

```
kyc-demo/
├── kyc_cli.py             # 🎯 交互式 CLI 工具（推荐使用）
├── agent_demo.py          # Agent 配置和使用示例
├── hello.py              # 基础测试文件
├── kyc_documents/        # KYC 文档存放目录
│   ├── 上市企业最新材料/  # 示例：企业材料文件夹
│   └── README.md
├── .env.example          # 环境变量配置示例
├── .gitignore
├── pyproject.toml        # 项目依赖配置
└── README.md
```

## CLI 使用示例

启动 CLI 后，你可以尝试以下问题：

### 基础操作

```
/help              # 显示帮助信息
/list              # 列出所有文档
/status            # 查看 Agent 状态
```

### 智能问答示例

```
帮我列出所有可用的文档

分析比亚迪的营业执照，提取公司基本信息

总结法人王传福的个人征信情况

检查企业材料是否完整，缺少哪些关键文档

汇总主要客户和供应商信息

分析财务报表中的关键指标

检查借款用途和董事会决议是否匹配
```

## Agent 配置说明

### ClaudeAgentOptions 参数

- **allowed_tools**: 允许 Agent 使用的工具列表
  - `Read`: 读取文件
  - `Write`: 写入文件
  - `Bash`: 执行 Shell 命令
  - `Grep`: 搜索文件内容
  - `Glob`: 通过模式查找文件
  - `Search`: 搜索功能

- **permission_mode**: 权限模式
  - `'acceptEdits'`: 自动接受编辑（测试环境）
  - `'ask'`: 需要人工确认（生产环境推荐）

- **cwd**: 工作目录设置

## 注意事项

- 请勿将真实的 API Key 提交到版本控制
- KYC 文档默认会被 `.gitignore` 忽略，保护隐私
- 生产环境建议使用 `permission_mode='ask'` 进行权限控制

## 资源链接

- [Claude Agent SDK 文档](https://docs.claude.com/en/docs/agent-sdk/overview)
- [Python SDK GitHub](https://github.com/anthropics/claude-agent-sdk-python)
- [PyPI Package](https://pypi.org/project/claude-agent-sdk/)
- [uv 文档](https://docs.astral.sh/uv/)
