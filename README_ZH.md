<div align="center">

# 言式则例

### 给 Agent 用的中文写作 skill

按场景切换写作规范，让 Agent 在日常说明、学术汇报和项目申报里写出清晰得体的中文。

[![中文写作](https://img.shields.io/badge/writing-Chinese-2b6cb0)](#现有风格)
[![MIT 许可](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

[English](README.md) | 简体中文

[现有风格](#现有风格) · [工作原理](#工作原理) · [安装](#安装) · [快速开始](#快速开始) · [常见问题](#常见问题)

</div>

## 为什么需要言式则例

一套默认口吻很难同时写好几类完全不同的中文材料。长任务结束后，Agent 给用户的汇报往往堆满自造代号、压缩短语和粗体标签；做学术汇报时，它容易把论文原文硬塞进幻灯片，把口播稿写成念不出口的书面语；写项目申报书时，又常把还没做的计划写成既成事实，或者顺手补出材料里没有的机制和指标。

**言式则例**把这些高频场景拆成独立的中文写作 skill。每种风格各自界定目标读者、适用边界、常见毛病和交付前的核对清单，让 Agent 按当前任务切到合适的写法，而不是靠在对话里反复补提示词凑合。

## 现有风格

### 讲解者指南（[`explainer-guide`](skills/explainer-guide/SKILL.md)）

适合用来写进展汇报、回答问题、请用户做决定，以及写给用户马上要读的说明文档。它让 Agent 站在读者的位置组织回复：先把结果和答案放在开头，换掉自己起的代号和陌生术语，用完整连贯的句子代替状态短语和粗体标签，写完后再按清单通读一遍。

> **改写前**：D3：建议仓外受控存档，仓内保留匿名派生版
>
> **改写后**：我建议把旧材料移出仓库另外保存，仓库里只留下匿名处理过的版本

### 学术汇报幻灯片与口播讲稿指南（[`academic-ppt-and-speech`](skills/academic-ppt-and-speech/SKILL.md)）

适合用来规划、制作、巡检和润色开题报告、学位论文答辩、会议报告和阶段学术汇报的可编辑幻灯片（`.pptx`）与配套口播讲稿（含演讲者备注）。核心做法是先逐字锁定母稿并做三到五页代表页试点，坚持高分辨率复用原图、复杂架构图混合分层、数学公式原生渲染和零 SVG 交付；口播稿按自然得体的答辩语速组织，保持人称和图文一致，并在每次改动后经回读、导出和逐页目视巡检收口。

### 项目申报写作指南（[`proposal-writing-guide`](skills/proposal-writing-guide/SKILL.md)）

适合依据已有材料和指定模板撰写、改写或审阅中文项目申报书正文与图表说明。它把前期已有成果、拟开展的工作、预期效果和验收目标区分清楚，核对动作主体和比较基线，不脑补材料无法支撑的机制或指标，审阅时按硬伤、待核和优化项分层给出可定位的最小改法。

> **改写前**：服务账号具备覆盖创建到停用的统一管控能力。
>
> **改后**：建成后，管理平台将对服务账号从创建到停用的全流程实行统一管理。

每种风格在 [`skills/`](skills/) 下各有独立目录，以后还会继续收录新的写作风格。

## 工作原理

- `skills/<name>/SKILL.md` 说明这份风格的适用与不适用边界、执行步骤和交付前的核对清单。
- `skills/<name>/references/` 按主题存放细则、反例和判断标准。Agent 只在遇到具体问题时按需读取，不把无关规则全塞进上下文。
- 每个 skill 目录都是跨工具通用的纯内容，不包含特定 Agent 的配置，直接放进任意支持 Agent Skills 的工具即可使用。

## 安装

所有支持 Agent Skills 的工具都采用同一种安装方法：克隆仓库后，把 `skills/` 下需要的风格目录复制（或软链接）到你所用 Agent 的 skills 目录。

```sh
git clone https://github.com/MagicGeekSquad/agent-style-lab.git
cd agent-style-lab

# 将 <skill-name> 替换为 explainer-guide、academic-ppt-and-speech 或 proposal-writing-guide
# 将 <skills-dir> 替换为你所用 Agent 的 skills 目录
mkdir -p <skills-dir>
cp -R skills/<skill-name> <skills-dir>/
```

常见工具的默认 `<skills-dir>` 位置：

- **Claude Code**：`~/.claude/skills`
- **Codex**：`~/.agents/skills`（旧版本为 `~/.codex/skills`）
- **其他支持 Agent Skills 的工具**：放进该工具读取 skill 的目录

如果你希望拉取仓库更新后自动生效，可以把 `cp -R` 换成 `ln -s "$(pwd)/skills/<skill-name>" "<skills-dir>/<skill-name>"`；采用复制安装时，拉取新版本后重新复制一次即可。

## 快速开始

装好以后，Agent 会在对应场景下自动选用合适的风格。你也可以在对话里点名调用，例如：

- `按 explainer-guide 的要求，把这件事讲给我听。`
- `按 academic-ppt-and-speech 的要求，协助我规划和制作这份学术汇报幻灯片与口播讲稿。`
- `按 proposal-writing-guide 的要求，根据已有的试验记录，检查这段前期基础的表述。`

## 常见问题

<details>
<summary>我已经有自己的写作要求，或者申报书和答辩有指定模板，可以一起用吗？</summary>

可以。你在对话里提出的要求，以及申报通知、指定模板或答辩规则的明确规定，始终优先于这里的指南。

</details>

<details>
<summary>可以只装其中一个风格吗？同时装多个会不会互相干扰？</summary>

每个风格都在独立目录里，可以按需单装，也可以全装。各份指南都在开头写明了适用和不适用边界，日常汇报、学术答辩和项目申报互不重叠，正常使用时不会互相干扰。

</details>

<details>
<summary>平时留作备查的工作记录或开发笔记需要用这些指南吗？</summary>

不需要。这里的风格面向明确的输出体裁或写给用户马上要读的内容；平时留作备查的内部记录，按项目自己的文档约定来写就可以。

</details>

## 卸载

删除对应 Agent skills 目录下的 `<skill-name>` 目录或软链接即可。

## 引用资料和版权

《讲解者指南》的每份参考文件末尾都列有资料出处，能在网上查阅的附有链接。出处里提到的 `sources/` 目录存放着核对引文用的原文摘录，在部分资料的转载许可确认之前保留在仓库之外。指南中的引文都很短并注明出处，版权归原作者；部分示例来自真实对话，已去掉项目名和使用环境。其余风格使用脱敏经验与通用构造例。

## 反馈和贡献

如果你在某个场景下发现难读、误改，或者想建议新的中文写作风格，欢迎[提 issue](https://github.com/MagicGeekSquad/agent-style-lab/issues)。

## 许可

仓库里的原创内容采用 [MIT 许可](LICENSE)。
