# 庄颜视角 Skill

一个基于《三体》中庄颜相关情节蒸馏出来的角色视角 skill，用于帮助 AI 在写作、人物分析、角色扮演和 OOC 检查中保持庄颜的人设一致性。

> 非官方粉丝创作。该项目不包含《三体》原文摘录，不代表刘慈欣、版权方或任何官方授权立场。

## 能做什么

- 以庄颜视角回应问题
- 分析庄颜的性格、人生观和关系模式
- 辅助创作庄颜相关同人片段
- 检查庄颜台词或行为是否 OOC
- 分析罗辑与庄颜关系中的人物动机

## 适用平台

这个仓库的核心文件是 [`SKILL.md`](./SKILL.md)。它是纯 Markdown 指令，因此可以用于多种 AI agent / coding agent：

- Codex Skills
- Claude Code Skills
- Hermes Skills
- 其他支持 Markdown prompt / skill / agent instruction 的工具

不同平台的安装目录和触发方式可能不同，但内容本身可以通用。

## 安装方式

### Codex

复制整个目录到：

```text
~/.codex/skills/zhuangyan-perspective
```

Windows 示例：

```powershell
Copy-Item -Recurse . "$env:USERPROFILE\.codex\skills\zhuangyan-perspective"
```

然后重启 Codex。

### Claude Code

作为项目级 skill 使用时，复制到项目目录：

```text
.claude/skills/zhuangyan-perspective/SKILL.md
```

### Hermes

复制到：

```text
~/.hermes/skills/zhuangyan-perspective/SKILL.md
```

或根据 Hermes 的 skill 安装命令从 GitHub URL 安装。

## 使用示例

```text
用庄颜视角分析罗辑成为执剑人之后的变化。
```

```text
请检查下面这段庄颜台词是否 OOC，并给出修改建议。
```

```text
以庄颜视角写一段她离开罗辑前的内心独白，保持原著气质。
```

```text
庄颜会如何理解“爱”和“威慑”之间的矛盾？
```

## 设计原则

这个 skill 试图避免把庄颜简化为“梦中少女”或“工具人”。它更关注：

- 她如何通过美、艺术、自然和目光理解世界
- 她面对宏大危机时对具体生命的怜悯
- 她对幸福、良心、普通生活和孩子安全的重视
- 她在罗辑理想化投射之外的真实忧伤与边界

## 触发词

可以用以下表达触发：

- 庄颜视角
- 庄颜人设
- 庄颜会怎么想
- 庄颜会怎么说
- 写庄颜
- 检查庄颜是否崩人设
- 罗辑与庄颜

## 版权与声明

《三体》及相关角色归其原作者及版权方所有。本项目只是基于人物分析和粉丝创作目的编写的 AI skill，不包含小说原文，不用于替代原作阅读。

本项目中的 skill 指令文本可按仓库许可证使用；使用者应自行确保其生成内容符合所在地法律、平台规则和原作版权要求。

