# ChatGPT OAI Skills

OpenAI 在 ChatGPT 沙箱环境（container/sandbox）下预置的 Skills 集合镜像。

本仓库收录了 ChatGPT 在沙箱中用来生成和处理办公文档的官方 Skills，包括：

| Skill | 说明 |
| --- | --- |
| [`docx`](./skills/docx) | 创建、编辑、修订（redline）与批注 `.docx` 文件，配合 `render_docx.py` 渲染 PNG 进行视觉 QA |
| [`pdfs`](./skills/pdfs) | PDF 的读取、检查、抽取、编辑、表单、OCR、密文涂黑、转换与对比，覆盖完整工作流 |
| [`slides`](./skills/slides) | 使用 `pptxgenjs` 或 `artifact_tool` 库构建、编辑与导出 PowerPoint 演示稿 |
| [`spreadsheets`](./skills/spreadsheets) | 基于 `artifact_tool` 创建、修改、分析与可视化 `.xlsx` 电子表格 |

## 目录结构

```
.
├── README.md
└── skills/
    ├── docx/
    │   ├── SKILL.md              # Skill 入口与说明
    │   ├── LICENSE.txt           # OpenAI 许可证
    │   ├── render_docx.py        # DOCX → PNG/PDF 渲染脚本
    │   ├── scripts/              # 处理 docx 的 Python 脚本（约 40 个）
    │   ├── tasks/                # 任务说明文档（约 22 个）
    │   ├── ooxml/                # OOXML 内部规范笔记
    │   ├── troubleshooting/      # 常见问题排查
    │   └── examples/             # 端到端烟雾测试样例
    │
    ├── pdfs/
    │   ├── SKILL.md
    │   ├── LICENSE.txt
    │   ├── scripts/              # PDF 处理脚本（约 20 个 Python + 3 个 Node.js）
    │   ├── js/                   # Node.js 工具（PDF.js 表单等）
    │   ├── tasks/                # 任务说明文档（约 15 个）
    │   ├── troubleshooting/
    │   └── examples/
    │
    ├── slides/
    │   ├── SKILL.md
    │   ├── LICENSE.txt
    │   ├── artifact_tool/        # artifact_tool Python 库的 API 文档与示例
    │   ├── pptxgenjs_helpers/    # PptxGenJS 的 JavaScript 辅助函数
    │   ├── container_tools/      # 容器端独立 Python 工具
    │   ├── slide_templates/      # 17 个 PowerPoint 模板（学术/品牌/咨询等）
    │   └── …
    │
    └── spreadsheets/
        ├── SKILL.md
        ├── LICENSE.txt
        ├── API_QUICK_START.md    # artifact_tool API 快速上手
        └── templates/            # 财务模型等模板
```

## 各 Skill 概览

### 1. [`docx`](./skills/docx) — Word 文档

对 `.docx` 文件进行**读取、创建、编辑、修订（redline）、批注**，配合严格的 **render → inspect PNG → iterate** 视觉验证工作流：

- **核心工具**：`render_docx.py` 把 docx 渲染成 PNG（可选 PDF）用于 QA。
- **能力范围**：样式、目录（TOC）、交叉引用、注释、修订跟踪、表格、章节、水印、权限保护、表单内容控件、无障碍审计、隐私清理、文档合并等。
- **输出原则**：除非用户明确要求，最终只交付请求的最终产物（例如任务要求 DOCX，就只给 DOCX，不要附带 PNG / PDF）。

详见 [`skills/docx/SKILL.md`](./skills/docx/SKILL.md)。

### 2. [`pdfs`](./skills/pdfs) — PDF 处理

**可靠、工作流驱动**的 PDF 处理套件，遵循 **render → verify → operate → re-render/verify** 闭环，覆盖：

- 读取 / 检查 / 抽取（文本、表单字段）
- 编辑、表单填写（含不可填写表单的调试）
- OCR、密文涂黑（redaction）
- 渲染、对比（parity/diff）、批量转换
- HTML / Markdown / LaTeX / LibreOffice → PDF

**选型提示**：若最终交付物是 PDF，对于文本密集的商务文档应优先用 **DOCX skill** 生成后再转换；类幻灯片布局优先用 **Slides skill** 生成后导出；纯程序化生成才直接用 ReportLab。

详见 [`skills/pdfs/SKILL.md`](./skills/pdfs/SKILL.md)。

### 3. [`slides`](./skills/slides) — 演示稿

构建、编辑与导出 PowerPoint 风格的演示稿，提供两条技术栈：

- **artifact_tool**（Python 2.2.6）：支持更高级的样式与版式控制，含完整 API 文档与示例。
- **pptxgenjs_helpers**（JavaScript）：PptxGenJS 的辅助函数集。

**可选起点**：`slide_templates/` 中提供 17 个分类模板（Academic、Brand_Design、Consulting_Proposal、Market_Research、Pitch_Deck、Project_Kick-off 等）。

详见 [`skills/slides/SKILL.md`](./skills/slides/SKILL.md)。

### 4. [`spreadsheets`](./skills/spreadsheets) — 电子表格

基于 `artifact_tool` 的 Python WorkBook API 创建、修改与分析 `.xlsx`：

- 新建带公式、单元格格式与结构化布局的工作簿 / 工作表
- 读取 / 分析已有数据（筛选、聚合、透视、指标计算）
- 在不破坏公式与引用的前提下修改已有工作簿
- 通过内嵌图表与样式做数据可视化
- 修改后重新计算 / 求值公式以刷新结果

**约束**：不要使用 `openpyxl`、`pandas` 等替代库；输入从 `/mnt/data` 读，输出到 `/mnt/data`；默认导出 `.xlsx`。

详见 [`skills/spreadsheets/SKILL.md`](./skills/spreadsheets/SKILL.md) 与 [`API_QUICK_START.md`](./skills/spreadsheets/API_QUICK_START.md)。

## 使用说明

每个 skill 都是自包含的：

1. 从对应目录的 `SKILL.md` 开始阅读，遵循其中规定的 **core loop / 非妥协约束**。
2. 在 sandbox 容器中调用 `scripts/` 下的脚本完成具体子任务。
3. 复杂场景下可参考 `tasks/` 下按场景组织的任务文档与 `ooxml/` / `troubleshooting/` 中的领域笔记。

## 许可证

仓库内每个 skill 目录中的 `LICENSE.txt` 由 **OpenAI, 2026** 持有版权，使用受你与 OpenAI 之间的服务协议约束。完整条款见：

- <https://openai.com/policies/row-terms-of-use/>
- <https://openai.com/policies/services-agreement/>

简而言之：禁止将本仓库材料提取、复制、二次分发、再授权给第三方；不得对这些材料进行逆向工程、反编译或反汇编。

## 来源

本仓库为 OpenAI 在 ChatGPT 沙箱中预置 Skills 的镜像，用于本地浏览、版本管理与协作。如需在 ChatGPT 中实际使用，请直接通过 ChatGPT 官方渠道加载。