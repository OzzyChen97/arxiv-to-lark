---
name: arxiv-to-lark
description: "arXiv 论文调研并写入飞书文档。当用户提供 arXiv 论文链接（如 arxiv.org/abs/...、arxiv.org/pdf/...）并要求调研、总结、分析该论文时使用。自动抓取论文内容和图片，生成全面总结、创新点分析、消融实验分析、研究启发与后续工作方向，创建飞书文档并附带原始 arXiv 链接。同时维护一个按领域分类的论文阅读清单文档，自动将新论文加入清单。"
---

# arXiv 论文调研 → 飞书文档

将 arXiv 论文转化为结构化的飞书调研文档，并维护论文阅读清单。

## 工作流

### Step 1: 获取论文信息

从用户提供的 arXiv URL 中提取论文 ID，然后并行获取：

1. **论文元数据** — 用 WebFetch 抓取 `https://arxiv.org/abs/{id}`，提取：标题、作者、摘要、提交日期、分类
2. **论文正文** — 用 WebFetch 抓取 `https://arxiv.org/html/{id}` 获取完整 HTML 正文（含图表链接）
3. **LaTeX 源码图片** — 下载源码包提取高清图片（优先使用）：
   ```bash
   export https_proxy=http://127.0.0.1:7892 http_proxy=http://127.0.0.1:7892
   curl -L -o /tmp/arxiv-{id}.tar.gz "https://arxiv.org/e-print/{id}"
   mkdir -p /tmp/arxiv-{id} && cd /tmp/arxiv-{id} && tar xzf /tmp/arxiv-{id}.tar.gz
   find . -name "*.png" -o -name "*.jpg" -o -name "*.pdf" | grep -v logo
   ```

**图片转换规则（重要）：**
- PNG/JPG 图片：直接使用
- **PDF 图片：必须转换为 PNG，飞书不支持 PDF 内联显示**
- 图片提取优先级：LaTeX 源码图片 > HTML 页面图片 > 无图纯文
- 如果需要代理：`export https_proxy=http://127.0.0.1:7892 http_proxy=http://127.0.0.1:7892`

**PDF → PNG 转换流程（按优先级依次尝试）：**

1. **首选：PyMuPDF（fitz）**— 渲染质量最好，自动白底，矢量图形处理最佳
   ```python
   python3 << 'PYEOF'
   import fitz
   from PIL import Image

   pdf_path = "/tmp/arxiv-{id}/figures/xxx.pdf"
   doc = fitz.open(pdf_path)
   page = doc[0]  # 第一页
   mat = fitz.Matrix(300/72, 300/72)  # 300 DPI
   pix = page.get_pixmap(matrix=mat, alpha=False)  # alpha=False = 白色背景
   pix.save("/tmp/fig-xxx-hires.png")

   # 缩放到合理尺寸（2000px 宽）
   img = Image.open("/tmp/fig-xxx-hires.png")
   w, h = img.size
   img.resize((2000, int(h * 2000 / w)), Image.LANCZOS).save("/tmp/fig-xxx.png", "PNG", optimize=True)
   doc.close()
   PYEOF
   ```
   - `alpha=False` 自动渲染白色背景（解决透明背景全黑问题）
   - 300 DPI 渲染后缩放到 2000px 宽，兼顾清晰度和文件大小
   - 输出通常 100-300KB，飞书上传无压力

2. **备选：`pdftocairo`**（当 PyMuPDF 不可用时）
   ```bash
   pdftocairo -png -r 200 -singlefile -f 1 -l 1 /tmp/arxiv-{id}/figures/xxx.pdf /tmp/fig-xxx
   ```

3. **备选：`pdftoppm`**（当 pdftocairo 也失败时）
   ```bash
   pdftoppm -png -r 200 -singlefile -f 1 -l 1 /tmp/arxiv-{id}/figures/xxx.pdf /tmp/fig-xxx
   ```

4. **⚠️ 禁止：直接用 `sips` 转 PDF**（`sips` 对矢量 PDF 会产生全黑图片）

5. **验证转换结果**：
   ```bash
   ls -la /tmp/fig-xxx.png                    # 文件大小 > 10KB
   sips -g pixelWidth -g pixelHeight /tmp/fig-xxx.png  # 尺寸 > 200x200
   ```

**进阶方案：PDF → SVG → 飞书 Whiteboard（矢量无损，效果最佳）**

对于重要的架构图/流程图（如 Figure 2），可以用 SVG whiteboard 嵌入，保持矢量清晰度：
```bash
# 1. PDF 转 SVG
pdftocairo -svg -f 1 -l 1 /tmp/arxiv-{id}/figures/xxx.pdf /tmp/fig-xxx.svg

# 2. 在飞书文档中插入 SVG whiteboard（用 lark-doc skill）
# 先读取 lark-doc/references/lark-doc-xml.md 了解 <whiteboard type="svg"> 语法
# 然后用 docs +update --command append 插入：
# <whiteboard type="svg"><svg>...完整的 SVG 内容...</svg></whiteboard>
```
- SVG whiteboard 在飞书中渲染为矢量图，放大不模糊
- 适合架构图、流程图、模型结构图
- 不适合包含大量光栅图像的 PDF（如照片、heatmap）

### Step 2: 深度分析论文

基于获取的内容，生成以下分析。**写作风格：中英文结合**（详见下方规范）。

**1. 论文总结**
- 研究背景与动机（Context & Motivation）
- 核心方法概述（Core Method）— 每个技术组件独立段落
- 主要实验结果与结论（Key Results）

**2. 消融实验分析**（重要，不可省略）
- 提取论文中所有消融实验（通常在 Experiments 的 Ablation Studies 部分）
- 用表格结构化展示每个消融维度、设置、结果和结论
- 消融图插入到对应消融分析之后
- **每个消融维度增加独立分析段落**，解释 why 而非 just what

**3. 创新点总结** — 3-5 个具体创新点，每个用 callout 块

**4. 研究启发与思考** — 方法论启发 + 领域影响，用 grid 分栏

**5. 后续工作方向** — 基于论文 Limitations 和 Future Work

**6. 关联论文** — 每篇附一句话描述

#### 写作风格规范（中英文结合）

**核心原则：中文为主体，英文术语为骨架**

1. **技术术语首次出现时中英对照**：用 `<b>英文术语</b>（中文翻译）` 格式
   - ✅ `<b>Flow Matching</b>（流匹配）`、`<b>Adaptive Layer Normalization（AdaLN）</b>`
   - ❌ 纯中文 `流匹配`（读者不知道英文原词）、纯英文 `Flow Matching`（不友好）

2. **关键概念用英文标注**：技术名词、方法名、指标名保留英文
   - ✅ `...通过 <b>Classifier-Free Guidance（CFG）</b>增强条件引导效果`
   - ✅ `...在 <b>OOD 泛化</b>（out-of-distribution generalization）上...`

3. **解释性内容用中文**：分析、推理、评价用流畅中文
   - ✅ `这表明合成数据的价值在于覆盖多样性，而非替代真实数据的物理真实性`
   - ❌ `This indicates synthetic data's value lies in coverage diversity...`

4. **数据和结论加粗突出**：数字、关键结论用 `<b>` 包裹
   - ✅ `从头训练仅 <b>48.5%</b>，预训练微调达 <b>83.6%</b>（<b>+35.1pp</b>）`

5. **每个技术组件独立段落**：不要把所有方法塞进一个段落，每个组件（VLM backbone、Action Expert、Unified Representation 等）各一段，段首用 `<b>组件名（Component Name）：</b>` 开头

6. **创新点 callout 格式**：
   ```xml
   <callout emoji="⭐">
     <p><b>N. English Title（中文标题）</b></p>
     <p>详细技术描述，中英结合...</p>
   </callout>
   ```

7. **关联论文格式**：每篇附一句话描述
   ```xml
   <p><a href="..."><b>Paper Title (Year)</b></a> — 一句话描述论文核心贡献和与本文的关系</p>
   ```

### Step 3: 创建论文总结文档

使用 `lark-doc` skill 创建文档。先读取以下文件：
- `../lark-shared/SKILL.md`
- `../lark-doc/references/lark-doc-xml.md`
- `../lark-doc/references/style/lark-doc-style.md`
- `../lark-doc/references/lark-doc-create.md`
- `../lark-doc/references/lark-doc-media-insert.md`

#### 3a. 文档结构（按行文逻辑组织）

```xml
<title>{论文标题} — 论文调研</title>
<callout emoji="📄" background-color="light-blue" border-color="blue">
  <p><b>arXiv:</b> <a href="https://arxiv.org/abs/{id}">{id}</a> | <b>作者:</b> {authors} | <b>领域:</b> {categories}</p>
  <p><b>代码：</b><a href="{github_url}">GitHub</a> | <b>博客：</b><a href="{blog_url}">{domain}</a></p>
  <p><b>一句话总结：</b>{核心贡献}</p>
</callout>
<h1>论文总结</h1>
  <!-- 1.1 背景 → Figure 1 总览图 -->
  <!-- 1.2 方法 → Figure 2 架构图 -->
  <!-- 1.3 训练 → Figure 3 训练流程图 -->
  <!-- 1.4 数据 → Figure 合成数据示例图 -->
  <!-- 1.5 结果 → Figure 实验结果图 -->
<h1>消融实验分析</h1>
  <!-- 每个消融维度用表格 + 对应消融图 -->
<h1>创新点分析</h1>
  <!-- 3-5 个 callout -->
<h1>研究启发与思考</h1>
  <!-- grid 分栏 -->
<h1>后续工作方向</h1>
  <!-- table -->
<h1>关联论文</h1>
  <!-- 末尾放相关 arXiv 链接 -->
```

**参考链接位置：** arXiv 链接、GitHub、博客放在顶部 callout 中与作者信息一起。末尾"关联论文"放相关 arXiv 链接。

#### 3b. 图片放置规则（核心）

**必须按原文的图位置放置图片**，不要把所有图堆在末尾：
- Figure 1（总览图）→ 紧跟"研究背景与动机"之后
- Figure 2（架构图）→ 紧跟"核心方法"描述之后
- Figure 3（训练流程）→ 紧跟"四阶段训练"描述之后
- 实验结果图 → 紧跟对应实验结果表格之后
- 消融实验图 → 紧跟对应消融分析表格之后

**操作方式：** `docs +media-insert` 总是在文档末尾追加图片。如果图片需要在中间位置：
1. 先用 `docs +media-insert` 上传图片（会到末尾）
2. 用 `docs +update --command block_move_after --block-id {目标位置block_id} --src-block-ids {图片block_id}` 移动到正确位置

#### 3c. 写入流程

用 `docs +create` 创建骨架（仅标题+callout），然后用 `docs +update --command append` 逐节追加：
1. 追加背景文字 → 上传 Figure 1
2. 追加方法文字 → 上传 Figure 2
3. 追加训练文字 → 上传 Figure 3
4. 追加数据文字 → 上传数据示例图
5. 追加结果文字+表格 → 上传结果图
6. 追加消融分析+表格 → 上传消融图
7. 追加创新点/启发/后续工作/关联论文

### Step 4: 维护论文阅读清单（⚠️ 不可跳过）

> **⚠️ CRITICAL：每次创建论文总结文档后，必须同步更新论文阅读清单。这是强制步骤，不可省略。**

阅读清单文档的 token 存储在 `~/.arxiv-to-lark/reading-list.json` 中。

**如果配置文件不存在** — 创建新清单文档并保存配置：
```bash
mkdir -p ~/.arxiv-to-lark
echo '{"reading_list_doc_id": "{doc_id}", "reading_list_url": "{url}"}' > ~/.arxiv-to-lark/reading-list.json
```

**更新清单流程：**

1. 读取配置：`cat ~/.arxiv-to-lark/reading-list.json`
2. 获取清单文档内容：`docs +fetch --api-version v2 --doc "{doc_id}" --detail with-ids`
3. 判断论文所属领域分组是否存在
4. **领域已存在** → 用 `block_replace` 替换该领域的表格，在 `</tbody>` 前追加新行：
   ```xml
   <tr>
     <td vertical-align="top"><p><a href="https://arxiv.org/abs/{id}">{论文标题}</a></p></td>
     <td vertical-align="top"><p>{作者}</p></td>
     <td vertical-align="top"><p>{YYYY-MM-DD}</p></td>
     <td vertical-align="top"><p><a href="{调研文档URL}">调研文档</a></p></td>
   </tr>
   ```
5. **领域不存在** → 用 `docs +update --command append` 新增领域标题 + 完整表格
6. 更新完成后输出清单文档链接

**输出要求：** 最终必须输出两个链接 — 论文调研文档链接 + 阅读清单文档链接

### Step 5: 自检与输出

1. 验证所有图片非空白：
   - 检查文件大小 > 1KB（小于 1KB 说明转换失败或空白）
   - 检查像素尺寸 > 100x100（太小说明转换异常）
   - PDF 转换的图片确认不是全黑（`pdftocairo` 优先，避免 `sips` 直接转 PDF）
2. 检查图片位置是否与原文对应
3. **确认阅读清单已更新**（Step 4 已执行）
4. 输出两个链接：
   - 📄 论文调研文档：`{文档URL}`
   - 📚 阅读清单文档：`{清单URL}`

### Step 6: 更新已有文档（可选）

当用户要求更新已有飞书文档中的图片或内容时：

#### 图片替换流程

1. **获取文档 block 结构**：`docs +fetch --api-version v2 --detail with-ids`，找到目标图片的 block ID
2. **上传新图片**：`docs +media-insert --doc {doc_id} --file ./new-fig.png --caption "..." --align center`
3. **删除旧图片**：`docs +update --command block_delete --block-id {old_img_block_id}`
4. **移动新图片到正确位置**：`docs +update --command block_move_after --block-id {anchor_block_id} --src-block-ids {new_img_block_id}`
   - anchor_block_id = 旧图片前面的段落 block ID

#### 内容增强流程

1. **获取目标段落 block ID**：通过 `docs +fetch --detail with-ids` 定位
2. **逐段替换**：`docs +update --command block_replace --block-id {paragraph_id} --content '<p>新内容</p>'`
3. **在指定位置插入新段落**：`docs +update --command block_insert_after --block-id {anchor_id} --content '<p>新段落</p>'`
4. **⚠️ 同一 block 只能 replace 一次**，多次修改需合并为一次操作

#### 图片上传注意事项

- `docs +media-insert --file` **只接受相对路径**，不接受 `/tmp/...` 绝对路径
- 需先 `cp /tmp/fig.png ./fig.png` 到当前目录，再用 `--file ./fig.png`
- 上传后用 `rm -f ./fig.png` 清理临时文件

## 注意事项

- **写作风格：中英文结合**（详见 Step 2 写作风格规范）
- LaTeX 公式用 `<latex>` 标签嵌入
- 如果 arXiv HTML 页面不可用，fallback 到 PDF 解读（使用 `pdf` skill）
- **PDF 图片必须转为 PNG 再上传**（飞书不支持 PDF 内联显示），优先用 PyMuPDF（`fitz`）渲染：`alpha=False` 白底 + 300 DPI + 缩放到 2000px 宽
- 阅读清单配置文件 `~/.arxiv-to-lark/reading-list.json` 在首次使用时自动创建
