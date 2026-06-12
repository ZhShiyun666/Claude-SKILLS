# claude-skills

我亲手编写的 Claude 自定义 skill 收藏。

Skill 是给 AI 的"操作手册":一个文件夹 + 一份 SKILL.md,把我个人的工作偏好固化成 AI 可以遵循的指令。

## 收录列表

| Skill | 用途 | 状态 |
|-------|------|------|
| [learning-through](./learning-through/) | 围绕上传的课件组织引导式教学:拆大纲 → 逐节讲解 → 由易到难出题 → 错点巩固 → SVG思维导图笔记 + HTML翻转复习卡片 | ✅ 可用 |

## 如何安装

1. 把 skill 文件夹压缩为 zip,后缀改为 `.skill`
2. 在 claude.ai 的 Customize > Skills 中上传(需开启 Code Execution 功能)
3. 新建对话即可触发

## 写 skill 的心法(自己踩坑总结)

- description 管"何时触发"且要写得宁多勿漏;正文管"如何做"
- 标题是路牌,指令写在路牌下面
- 流程(有序步骤)和原则(贯穿要求)分开存放
- 在数量、格式、媒介这些 AI 容易"掷骰子"的地方给出明确规格
- 说目的,不只说动作:AI 理解了为什么,边缘情况才能做对
