# Marc Newson Perspective Skill

这是一个面向 Codex / Claude skills 结构的 Marc Newson（马克·纽森）人物视角技能包。

它不是“Newson 风格关键词库”，而是一套从公开资料、作品和采访中交叉提炼出的设计方法论，用于产品设计指导、产品优化、设计修改和 AI 设计图提示词生成。

## 核心内容

- **道**：让物件成为被身体理解的长期存在
- **势**：判断技术、材料、身体、文化、消费和跨界的力量场
- **法**：7 个由交叉证据提炼的核心心智模型
- **术**：12 条可执行设计决策启发式
- **器**：设计诊断表、案例映射库、AI 出图协议和输出模板

## 文件结构

```text
.claude/skills/marc-newson-perspective/
├── SKILL.md
├── references/
│   ├── research/
│   │   ├── 01-writings.md
│   │   ├── 02-conversations.md
│   │   ├── 03-expression-dna.md
│   │   ├── 04-external-views.md
│   │   ├── 05-decisions.md
│   │   └── 06-timeline.md
│   └── verification.md
└── scripts/
    ├── download_subtitles.sh
    ├── merge_research.py
    ├── quality_check.py
    └── srt_to_transcript.py
```

## 证据纪律

Skill 中的方法论来自三类资料交叉印证：

- 本人直接表达：采访、对话、视频、官方项目说明
- 实际作品行为：Lockheed Lounge、Embryo Chair、Ikepod、Ford 021C、Qantas、Apple Watch、RED Leica、Ressence Type 3 MN、Ferrari Luce 等
- 外部机构确认：Gagosian、TASCHEN、Philadelphia Museum of Art、Dezeen、Vanity Fair 等

Skill 明确区分：

- **他说过的**
- **他做过的**
- **由模型迁移的建议**

## 安装方式

将目录复制到目标项目：

```bash
cp -R .claude/skills/marc-newson-perspective /path/to/project/.claude/skills/
```

也可以使用已打包文件：

```text
marc-newson-perspective-skill.zip
```

## 验证

质量检查命令：

```bash
python3 .claude/skills/marc-newson-perspective/scripts/quality_check.py .claude/skills/marc-newson-perspective/SKILL.md
```

当前验证结果：6/6 通过。

## 主要来源

- Marc Newson Ltd Projects
- TASCHEN `Marc Newson. Works 84-24`
- Gagosian artist page
- IDSA `Cracking the Code!`
- Car Design News Milan 2024 interview
- November Magazine interview
- Gagosian Quarterly with Ruth Rogers
- Ferrari Luce official page
- Ressence Type 3 MN official page

