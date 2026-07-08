# 大蓝书.skills

<p align="center">
  <img src="assets/banner.png" alt="大蓝书.skills 横幅" width="100%">
</p>

大蓝书是一个面向 Codex/Agent 的中文互联网话语研究技能，用于分析「散帅/独立男性」相关的反讽、镜像反转、版本化人设和评论区接梗现象。

项目定位是人文社科研究与语境理解，不用于网暴、刷屏、性别敌意动员或对真实个人的羞辱。

## 能做什么

- 将评论或短文本归类到 10 类话语模式。
- 分析镜像反转、荒诞放大、语义重命名、互文接梗等修辞机制。
- 生成非定向、低伤害的风格示例，用于研究、说明和比较。
- 为已有文本打标签，辅助整理中文互联网性别话语样本。

## 目录

```text
big-blue-book/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
├── assets/
│   ├── banner.png
│   ├── skill-output-example.png
│   └── xiaohongshu-red-skill.png
└── references/
    └── source-materials.md
```

## 使用方式

把 `big-blue-book/` 作为一个 Codex skill 目录安装或放入你的 skills 路径。显式调用时可以使用类似提示：

```text
Use $big-blue-book to analyze this Chinese internet gender-discourse meme as humanities and social-science material.
```

中文示例：

```text
使用 $big-blue-book 分析这段散帅评论，标注话语模式、修辞机制和边界风险。
```

## 数据说明

`references/source-materials.md` 收录的是 2026-07-08 从抖音公开页面整理的匿名化摘录。公开版本已移除用户昵称、头像、地区、相对发布时间、主页信息和互动计数，只保留用于模式归纳的文本片段与来源链接。

这些材料包含反讽、性别对立、贞洁羞辱、地域/经济身份调侃和夸张拒斥等内容。引用和生成时应保持研究语境，不把样本当作事实结论或作者立场。

## 示例截图

### 调用效果

下图展示了调用 `big-blue-book` 后按 P1-P10 输出十条话语模式示例的效果。

![大蓝书技能调用效果](assets/skill-output-example.png)

### 小红书 Red Skill

该技能已同步到小红书创作服务平台的 Red Skill 管理页，并处于生效状态。截图仅用于说明发布状态，不代表平台背书。

![小红书 Red Skill 管理页](assets/xiaohongshu-red-skill.png)

## 安全边界

- 优先做分析、归类、标注和学术化解释。
- 生成内容只用于非定向风格示例，不指向真实个人、账号、机构或可识别小群体。
- 不生成真实威胁、骚扰话术、隐私暴露、煽动攻击或平台刷屏内容。
- 涉及敏感身份标签时，优先使用转述、抽象占位或低伤害改写。

## 发布前检查

本目录不需要 GitHub token、API key 或平台 cookie。公开前仍建议在仓库根目录复扫一次：

```bash
rg -n -a -uu '(github_pat_[A-Za-z0-9_]{20,}|gh[pousr]_[A-Za-z0-9_]{20,}|-----BEGIN [A-Z ]*PRIVATE KEY-----|AKIA[0-9A-Z]{16}|sk-[A-Za-z0-9_-]{20,})' .
```

横幅位于 `assets/banner.png`，带有 OpenAI/C2PA provenance 元数据；这不是凭证，但会显示图片生成来源。

## License

本仓库使用 Apache-2.0 License。语料摘录与图片素材的再分发边界请结合平台规则和实际发布需求另行确认。
