---
name: ai-structured-thinking
description: "Use when user gives thoughts/会议转写/纪要 for 六维拆解→高维抽象→qwen-image图形化."
version: 1.0.0
license: MIT
metadata:
  hermes:
    tags: [thinking, decomposition, visualization, qwen-image, workflow]
    category: methodology
---

# AI 结构化思考（四维拆解 → 高维抽象 → 图形化）

用户把一组独立思考/隐喻映射交给你，要求：拆分为时间/空间/关系/元素/变量 → 抽象高维形态 → 整理架构映射 → qwen-image-3.0-pro 图形化 → 输出到 `Work/Output/AI结构化思考/`。这是**连续系列任务**（用户逐条给思考），每完成一条等下一题。

**输入载体（五种，任选其一）**：
1. 用户直接给出思考文本（隐喻映射表/架构清单）
2. 会议录音转写：钉钉听记 URL → 先加载 `dingtalk-minutes-extraction` 技能取转写全文；飞书妙记 → 加载 `lark-minutes`
3. 纪要文档：本地 md/docx/pdf 直接读入
4. 论文：本地 PDF 用 read_file 读（自动转文本），arxiv 链接用 `arxiv` 技能或 web_extract
5. 公众号推文：URL 用 web_extract 抓取；抓不到（反爬）时加载 `wechat-scraping-toolchain` / `wechat-article-to-obsidian` 技能

**若输入是非结构化长文（转写/纪要/论文/推文）**：先抽取其中核心观点/隐喻/架构陈述（长文通常信息密度低，只提炼与「思考」相关的映射关系，丢弃背景叙述与冗余论证），再走五步流程。分析与输出形态与文本输入完全一致。

## 五步流程

### 1. 六维拆解（每个维度用表/图呈现）
- **时间（顺序）**：生命周期阶段表（播种→扎根→生长→…→循环），附关键时间特征（持续供给/周期循环）
- **空间（结构）**：ASCII 分层图 + 分层命名（基础层/承载层/能力层 + 外部资源层 + 双向流）
- **关系（连接与影响）**：关系类型表——支撑/供给/转化/挂载/反馈，每行含连接与影响方向
- **元素（符号映射）**：符号→实体映射表 + 性质分类（环境因子/转化机制/结构骨架/物质流）
- **变量（影响因素）**：变量域表——环境/结构/过程/流/动态风险，每行含系统影响
- **本体（本质存在，2026-08-28 新增）**：系统的基本存在单元/核心实体表——每实体的不可约减本质属性 + 类别归属（它"是什么"）；与变量的对照：**变量是可变属性，本体是不可变本质**（变量回答"什么在变化"，本体回答"什么定义了它"）

### 2. 高维抽象
一句话核心命题（把隐喻升华成原理，如「AI 系统不是机器，是生命体」）+ **架构-实体映射双视图（2026-08-28 起）**：
- **关系/结构视图**（静态拓扑）：ASCII 图，谁支撑谁、谁连接谁、层级归属
- **流程/循环视图**（动态流转，**如存在**）：输入→处理→输出闭环、生命周期循环、反馈回路、流水线顺序；**若本思考无显式流程/循环，明确标注「无」，不要硬造**
这一步是用户要的"高维形态"，不能省略。

### 3. 写分析文档
`Work/Output/AI结构化思考/{NN}-{主题}/`，两位序号递增，每思考独立子目录。内容 = 六张表 + 高维抽象 + 图形化意图。模板见 `templates/analysis-doc-template.md`。

### 4. qwen-image 意图描述 + 生成
写 `prompts.json`（key=`NN_主题`，value=高层意图），然后：
```bash
python "C:/Users/Aorus/.hermes/skills/qwen-image-generate/generate.py" \
  --prompts prompts.json --output . --style-preset none --api-key "<key>"
```
prompt 写法（高层意图，不写排版细节）：
- 核心映射**逐条列出**（实体→符号→中文字幕要求），模型自己决定版式
- 画面分层要求（如天上资源层/中层结构/地下剖面）
- 风格描述放 prompt 末尾（本项目默认：扁平信息图，浅米白背景，绿系主色，信息密度高）

### 5. 验证并交付
vision_analyze 检查：①所有映射是否呈现 ②中文错字/乱码 ③结构清晰度。零错字才算交付。回复格式：MEDIA 图链接 + 四维摘要 + 高维抽象一句话 + 文档路径。

## Pitfalls

1. **MSYS 路径转换**：`python ~/.hermes/skills/...`（引号内）会被转成 `C:\c\Users\...` 报错。必须写原生路径 `C:/Users/Aorus/.hermes/skills/qwen-image-generate/generate.py`。脚本当前 key 状态见 references。
2. **双 key 容灾**：`Work/Tools/qwen-ppt-pack/config.json` 存两个 api_key。第一个 403 立即换第二个重跑，不要停。
3. **qwen-image 会自行补充细节**（健康度面板/指标卡等装饰），只要核心映射全部正确即可接受，不需要重画。
4. **失败续跑**：删掉失败的小 PNG（<1KB）后重跑 generate.py 只补缺失图。
5. **图片未落地前不交付**：生成成功 = API 返回 + PNG 落盘（>1KB）+ vision 验证三件事都成立。

## 输出约定（2026-08-28 起：每思考独立子目录）

```
Work/Output/AI结构化思考/
├── 01-AI系统生态隐喻/
│   ├── 01-分析.md
│   ├── 01_AI生态树.png
│   └── prompts.json
└── 02-智能体系统架构/
    ├── 02-分析.md
    ├── 02_智能体架构.png
    └── prompts.json
```

- **每个思考独立子目录**，目录名 `NN-主题`（两位序号）；内部：`NN-分析.md` + `NN_主题.png` + `prompts.json`
- 已生成于根目录的旧文件迁移到对应子目录后再继续

## 支持文件
- `references/example-01-ai-ecosystem-tree.md` — 首个成功实例（AI生态树）：完整 prompt、key 状态、验证结果
- `templates/analysis-doc-template.md` — 分析文档骨架（五表结构可直接套用）
