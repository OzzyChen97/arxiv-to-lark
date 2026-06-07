# arxiv-to-lark

> 将 arXiv 论文一键转化为结构化的飞书（Lark）调研文档，自动抓取图片、深度分析论文、维护阅读清单。

[English](#english) | 中文

---

## 📖 功能概述

**arxiv-to-lark** 是一个 AI Agent Skill，用于自动化 arXiv 论文的调研流程。只需提供一个 arXiv 链接，Agent 会自动完成以下工作：

### 🔄 完整工作流

| 步骤 | 说明 |
|------|------|
| **Step 1** | 📥 获取论文信息：自动抓取论文元数据、正文内容、LaTeX 源码中的高清图片 |
| **Step 2** | 🔍 深度分析：生成论文总结、消融实验分析、创新点、研究启发、后续方向、关联论文 |
| **Step 3** | 📄 创建飞书文档：生成结构化的飞书文档，图片按原文位置嵌入 |
| **Step 4** | 📚 维护阅读清单：自动将新论文加入按领域分类的阅读清单文档 |
| **Step 5** | ✅ 自检输出：验证图片质量，输出文档链接和阅读清单链接 |
| **Step 6** | 🔄 更新文档（可选）：支持替换图片、增强已有文档内容 |

### ✨ 核心特性

- **🖼️ 高清图片提取**：优先从 LaTeX 源码提取原始图片，支持 PDF→PNG 高质量转换（PyMuPDF 300DPI）
- **📊 结构化分析**：自动生成论文总结、消融实验表格、创新点 callout、研究启发等
- **🌐 中英文结合**：技术术语中英对照，分析内容用流畅中文
- **📑 图片精准嵌入**：图片按原文位置放置（Figure 1→背景后，Figure 2→方法后），而非堆在末尾
- **📋 自动阅读清单**：每次调研自动更新按领域分类的论文阅读清单
- **✏️ 文档更新**：支持替换图片、增强已有文档内容

---

## 🚀 安装指南

### 前置要求

| 依赖 | 说明 | 安装方式 |
|------|------|---------|
| **lark-cli** | 飞书 CLI 工具，用于操作飞书文档 | 见下方 |
| **Python 3** | 用于 PDF 图片转换 | 系统自带或 `brew install python3` |
| **PyMuPDF** | PDF 渲染库（首选） | `pip3 install PyMuPDF Pillow` |
| **poppler-utils** | PDF 转图片备选工具 | `brew install poppler` |
| **curl** | 下载 arXiv 源码 | 系统自带 |

### 第一步：安装 lark-cli

```bash
# macOS / Linux
curl -fsSL https://lark-cli.ai/install.sh | bash

# 或通过 npm
npm install -g lark-cli

# 验证安装
lark-cli --version
```

### 第二步：配置飞书应用

```bash
# 初始化配置（会引导你完成飞书应用的绑定）
lark-cli config init --new
```

按照终端提示完成以下操作：
1. 打开终端输出的授权链接
2. 在飞书中完成授权
3. 等待配置完成

### 第三步：安装 Python 依赖

```bash
# 安装 PyMuPDF（PDF → PNG 高质量转换）
pip3 install PyMuPDF Pillow

# 安装 poppler（备选方案，用于 pdftocairo / pdftoppm）
# macOS
brew install poppler

# Ubuntu/Debian
sudo apt-get install poppler-utils
```

### 第四步：安装 Skills

将本仓库的 `skills/` 目录复制到你的 AI Agent 的 skills 目录：

#### Claude Code

```bash
# 克隆仓库
git clone https://github.com/OzzyChen97/arxiv-to-lark.git
cd arxiv-to-lark

# 复制 skills 到 Claude Code 的 skills 目录
cp -r skills/* ~/.claude/skills/

# 同时需要复制 lark-doc 到 qoderworkcn 目录（lark-doc 依赖位置）
mkdir -p ~/.qoderworkcn/skills/
cp -r skills/lark-doc ~/.qoderworkcn/skills/
cp -r skills/lark-shared ~/.qoderworkcn/skills/
```

#### 其他 AI Agent 平台

将 `skills/arxiv-to-lark/` 目录复制到对应平台的 skills 目录：

| 平台 | Skills 目录 |
|------|------------|
| Claude Code | `~/.claude/skills/` |
| Qwen | `~/.qwen/skills/` |
| Trae | `~/.trae-cn/skills/` |
| Qoder | `~/.qoder/skills/` |
| Codex | `~/.codex/skills/` |

> **注意**：`lark-doc` 和 `lark-shared` 是依赖的底层 skills，需要放在 `~/.qoderworkcn/skills/` 目录下。

### 第五步：配置代理（可选）

如果你的网络环境需要代理访问 arXiv，在 `~/.claude/settings.local.json` 中添加：

```json
{
  "permissions": {
    "allow": [
      "Bash(export https_proxy=http://127.0.0.1:7892 http_proxy=http://127.0.0.1:7892 *)"
    ]
  }
}
```

或者在使用时手动设置代理地址。

---

## 📝 使用方法

### 基本用法

在 AI Agent 中输入：

```
帮我调研这篇论文 https://arxiv.org/abs/2401.12345
```

或使用 OpenAI 兼容接口的默认 prompt：

```
帮我调研这篇论文 https://arxiv.org/abs/xxxx.xxxxx
```

### Agent 会自动完成：

1. **抓取论文内容** — 从 arXiv 获取元数据、正文、图片
2. **深度分析** — 生成中英文结合的结构化分析
3. **创建飞书文档** — 包含论文总结、消融实验、创新点等
4. **更新阅读清单** — 自动加入按领域分类的清单
5. **输出链接** — 返回文档链接和阅读清单链接

### 输出示例

```
📄 论文调研文档：https://xxx.feishu.cn/docx/xxxxx
📚 阅读清单文档：https://xxx.feishu.cn/docx/yyyyy
```

### 更新已有文档

```
帮我把这篇论文的 Figure 2 替换成更清晰的版本
https://arxiv.org/abs/2401.12345
```

---

## 📁 项目结构

```
arxiv-to-lark/
├── README.md                          # 本文档
├── LICENSE                            # MIT 许可证
└── skills/
    ├── arxiv-to-lark/                 # 主 skill
    │   ├── SKILL.md                   # Skill 定义（工作流、规则）
    │   └── agents/
    │       └── openai.yaml            # Agent 接口定义
    ├── lark-doc/                      # 飞书文档操作 skill（依赖）
    │   ├── SKILL.md
    │   └── references/
    │       ├── lark-doc-xml.md        # XML 语法规范
    │       ├── lark-doc-create.md     # 创建文档
    │       ├── lark-doc-fetch.md      # 获取文档
    │       ├── lark-doc-update.md     # 更新文档
    │       ├── lark-doc-md.md         # Markdown 格式
    │       ├── lark-doc-media-insert.md
    │       ├── lark-doc-media-download.md
    │       ├── lark-doc-media-preview.md
    │       ├── lark-doc-whiteboard.md
    │       └── style/
    │           ├── lark-doc-style.md
    │           ├── lark-doc-create-workflow.md
    │           └── lark-doc-update-workflow.md
    ├── lark-shared/                   # 飞书共享认证 skill（依赖）
    │   └── SKILL.md
    └── pdf/                           # PDF 处理 skill（依赖）
        └── SKILL.md
```

---

## ⚙️ 配置

### 阅读清单配置

首次使用时，系统会自动创建配置文件 `~/.arxiv-to-lark/reading-list.json`：

```json
{
  "reading_list_doc_id": "你的飞书文档ID",
  "reading_list_url": "https://xxx.feishu.cn/docx/你的飞书文档ID"
}
```

### 飞书权限

需要在飞书开发者后台开通以下权限（scope）：

| 权限 | 说明 |
|------|------|
| `docx:document` | 读写飞书文档 |
| `drive:drive` | 访问云空间 |
| `im:message` | 发送消息（可选） |

---

## 🔧 常见问题

### Q: PDF 图片转换后是全黑的？

**A**: 不要使用 `sips` 直接转换 PDF。请使用 PyMuPDF（推荐）或 `pdftocairo`：

```bash
# 推荐：PyMuPDF
pip3 install PyMuPDF Pillow

# 备选：pdftocairo（poppler-utils）
brew install poppler
```

### Q: 无法访问 arXiv？

**A**: 需要配置代理。在终端设置：

```bash
export https_proxy=http://127.0.0.1:7892
export http_proxy=http://127.0.0.1:7892
```

### Q: 飞书文档创建失败？

**A**: 检查 lark-cli 配置和权限：

```bash
# 检查配置
lark-cli config show

# 重新授权
lark-cli auth login --domain docx
```

### Q: 图片上传失败？

**A**: `docs +media-insert --file` 只接受相对路径，不接受 `/tmp/...` 绝对路径。需要先复制到当前目录：

```bash
cp /tmp/fig.png ./fig.png
lark-cli docs +media-insert --doc <doc_id> --file ./fig.png
rm -f ./fig.png
```

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建特性分支：`git checkout -b feature/amazing-feature`
3. 提交更改：`git commit -m 'Add amazing feature'`
4. 推送分支：`git push origin feature/amazing-feature`
5. 提交 Pull Request

---

## 📄 许可证

本项目基于 MIT 许可证开源。详见 [LICENSE](LICENSE) 文件。

---

## 🙏 致谢

- [lark-cli](https://github.com/nicepkg/lark-cli) — 飞书 CLI 工具
- [arXiv](https://arxiv.org/) — 开放获取学术论文平台
- [PyMuPDF](https://pymupdf.readthedocs.io/) — PDF 处理库

---

<a id="english"></a>

## English

### Overview

**arxiv-to-lark** is an AI Agent Skill that automates the research workflow for arXiv papers. Simply provide an arXiv link, and the Agent will:

1. **Fetch paper info** — Extract metadata, full text, and high-res figures from LaTeX source
2. **Deep analysis** — Generate structured analysis with bilingual (Chinese-English) writing style
3. **Create Lark document** — Build a formatted Feishu/Lark document with inline figures
4. **Maintain reading list** — Auto-update a field-organized reading list document
5. **Self-check & output** — Validate images and return document links

### Installation

```bash
# 1. Install lark-cli
curl -fsSL https://lark-cli.ai/install.sh | bash

# 2. Configure Feishu app
lark-cli config init --new

# 3. Install Python dependencies
pip3 install PyMuPDF Pillow

# 4. Install poppler (optional, for pdftocairo)
brew install poppler  # macOS
# sudo apt-get install poppler-utils  # Ubuntu

# 5. Clone and install skills
git clone https://github.com/OzzyChen97/arxiv-to-lark.git
cd arxiv-to-lark
cp -r skills/* ~/.claude/skills/
mkdir -p ~/.qoderworkcn/skills/
cp -r skills/lark-doc ~/.qoderworkcn/skills/
cp -r skills/lark-shared ~/.qoderworkcn/skills/
```

### Usage

```
帮我调研这篇论文 https://arxiv.org/abs/2401.12345
```

The Agent will automatically:
- Fetch paper content and figures from arXiv
- Generate a structured analysis document in Feishu/Lark
- Update your reading list organized by research field
- Return both document links

### Key Features

- **High-res figure extraction**: Prioritizes LaTeX source images, PDF→PNG via PyMuPDF at 300DPI
- **Structured analysis**: Paper summary, ablation experiments, innovation points, research insights
- **Bilingual style**: Technical terms in English with Chinese translations, analysis in fluent Chinese
- **Smart figure placement**: Figures embedded at corresponding positions (not dumped at the end)
- **Auto reading list**: Every paper automatically added to a field-categorized reading list

### License

MIT License. See [LICENSE](LICENSE) for details.
