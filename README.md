# dsh-qwen-doc

一个 DeepSeek Harness（DSH）技能：用「千问风格」排印单页网页文档（HTML）。

暖纸底色、衬线正文、赭红单一强调色、粘性目录，以及结论 / 易错 / 步骤 / 练习四类语义块。适合学习笔记、专题复习、知识整理、技术说明这类需要长时间阅读的文档。

![qwen-doc 预览：二分查找示例页](assets/preview.png)

## 安装

把本仓库内容复制到 DSH 的技能目录：

```powershell
# Windows 默认位置
git clone https://github.com/terraspere7-sys/dsh-qwen-doc "$env:USERPROFILE\.dsh\skills\qwen-doc"
```

技能目录默认扫描 `~/.dsh/skills`。复制后新会话即可在技能目录里看到 `qwen-doc`；若已在运行，等下一次目录刷新或重启 DSH。

## 使用

直接说需求即可触发：

- 「写一份网页文档 / HTML 学习笔记」
- 「要千问那种风格」
- 或明确点名：「用 qwen-doc」

它会在写之前要求先定主题与大纲，然后按固定节奏成稿：**结论 → 破题路线 → 易错 → 步骤 → 点睛**。

## 内容

| 文件 | 说明 |
|---|---|
| `SKILL.md` | 设计契约、组件清单、内容范式、写作规则、自检清单、与相邻技能的边界 |
| `assets/template.html` | 完整骨架与全部 CSS，含 `{{...}}` 占位符，复制即用 |
| `assets/example.html` | 两节成品示例（二分查找），演示全部组件 |

先看示例：`assets/example.html`（浏览器打开即可，无需构建）。

## 设计要点

- **一种颜色一种语义**：赭红只给结论 / 序号 / 目录悬停，蓝给 h4 / 练习，琥珀给易错。
- **排印而非卡片**：纸面 + 细线，不用外阴影、圆角卡片、渐变。
- **内容先于样式**：每个知识点以结论块开头，易错点成对给出「错误写法 → 正确做法」。

## 依赖与限制

- 正文衬线依赖本机中文字体（Songti SC / SimSun / Source Han Serif SC 任一）。
- 公式走 MathJax CDN，需联网；离线打开会显示 LaTeX 源码（页脚已如实说明）。
- 不用于 `.docx/.pptx/.xlsx/.pdf`（走 office 系列技能），也不用于 DSH 插件界面。
