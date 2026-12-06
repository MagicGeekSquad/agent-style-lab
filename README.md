<div align="center">

# agent-style-lab

### Chinese writing-style skills for agents

Scenario-specific writing skills that help agents explain progress clearly, prepare academic presentations and draft grounded project proposals in Chinese.

[![Chinese writing](https://img.shields.io/badge/writing-Chinese-2b6cb0)](#available-styles)
[![MIT license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

English | [简体中文](README_ZH.md)

[Styles](#available-styles) · [How it works](#how-it-works) · [Installation](#installation) · [Quick start](#quick-start) · [FAQ](#faq)

</div>

## Why agent-style-lab?

One default voice rarely fits every kind of Chinese writing an agent is asked to produce. After a long task, a progress update can turn into invented codes, clipped status fragments and bold labels. Academic slides easily turn into walls of copied paper text paired with stiff written-style speaker scripts. Project proposals often slip into describing planned work as already done or filling gaps with unsupported mechanisms and metrics.

**agent-style-lab** splits these scenarios into focused Chinese writing-style skills. Each skill defines its audience, boundaries, common failure modes and a pre-delivery checklist so the agent can switch cleanly to the right style instead of relying on ad-hoc prompting.

## Available styles

### Explainer Guide ([`explainer-guide`](skills/explainer-guide/SKILL.md))

For progress updates, answers, requests for decisions and short documents meant to be read right away. It helps the agent write from the reader’s perspective: put the outcome first, replace invented codes and unfamiliar jargon, connect facts in complete sentences instead of status fragments and bold labels, and review the draft against a checklist before sending.

> **Before**: D3：建议仓外受控存档，仓内保留匿名派生版 *(“D3: Recommend controlled archiving outside the repository, with an anonymized derivative retained in the repository.”)*
>
> **After**: 我建议把旧材料移出仓库另外保存，仓库里只留下匿名处理过的版本 *(“I suggest moving the old materials out of the repository and saving them separately, keeping only the anonymized versions in the repository.”)*

### Academic PPT and Speech Guide ([`academic-ppt-and-speech`](skills/academic-ppt-and-speech/SKILL.md))

For planning, building, auditing and polishing editable slides (`.pptx`) and paired spoken scripts with speaker notes for Chinese thesis proposals, defenses, conference talks and research updates. It locks copy in a single source before piloting three to five representative slides, favors high-resolution paper figures, layered editable diagrams, native vector equations and zero-SVG output, keeps spoken scripts natural at defense pace, and closes every edit with readback, real-app export and page-by-page visual inspection.

### Project Proposal Writing Guide ([`proposal-writing-guide`](skills/proposal-writing-guide/SKILL.md))

For drafting, revising and reviewing Chinese project proposals and figure/table descriptions strictly from provided materials and official templates. It keeps completed prior work, planned tasks, expected outcomes and acceptance targets distinct, checks action subjects and comparison baselines, blocks unsupported claims, and structures reviews into critical defects, items needing verification and optional polish.

> **Before**: 服务账号具备覆盖创建到停用的统一管控能力。*(“Service accounts have unified governance capabilities from creation to deactivation.”)*
>
> **After**: 建成后，管理平台将对服务账号从创建到停用的全流程实行统一管理。*(“Once built, the management platform will provide unified management of service accounts from creation through deactivation.”)*

Each style lives in its own directory under [`skills/`](skills/). More styles will be added over time.

## How it works

- `skills/<name>/SKILL.md` sets out when a style applies (and when it does not), the workflow for each task and the pre-delivery checklist.
- `skills/<name>/references/` holds detailed rules, examples and edge cases loaded only when relevant, keeping context focused.
- Each directory under `skills/` is pure, tool-agnostic content with no agent-specific config files, so it drops directly into any tool that supports Agent Skills.

## Installation

Installation is the same across all tools that support Agent Skills: clone the repository, then copy (or symlink) the style directory you want into your agent’s skills directory.

```sh
git clone https://github.com/MagicGeekSquad/agent-style-lab.git
cd agent-style-lab

# Replace <skill-name> with explainer-guide, academic-ppt-and-speech or proposal-writing-guide
# Replace <skills-dir> with your agent's skills directory
mkdir -p <skills-dir>
cp -R skills/<skill-name> <skills-dir>/
```

Default `<skills-dir>` locations for common agents:

- **Claude Code**: `~/.claude/skills`
- **Codex**: `~/.agents/skills` (older versions use `~/.codex/skills`)
- **Other agents**: whichever directory your tool loads skills from

To keep your installed copy synced automatically after `git pull`, replace `cp -R` with `ln -s "$(pwd)/skills/<skill-name>" "<skills-dir>/<skill-name>"`. If you copied the directory, re-run the copy command after pulling updates.

## Quick start

Once installed, an agent can pick the matching style automatically when the task fits. You can also invoke a style by name:

- `按 explainer-guide 的要求，把这件事讲给我听。`
- `按 academic-ppt-and-speech 的要求，协助我规划和制作这份学术汇报幻灯片与口播讲稿。`
- `按 proposal-writing-guide 的要求，根据已有的试验记录，检查这段前期基础的表述。`

## FAQ

<details>
<summary>What if I already have writing instructions or an official template?</summary>

Your explicit instructions in the conversation, as well as any official call notice, proposal template or defense format rules, always take priority over these guides.

</details>

<details>
<summary>Can I install only one style, or install all of them together?</summary>

Each style is self-contained, so you can install any subset or all of them. Every guide defines clear scope boundaries—progress updates, academic presentations and project proposals do not overlap—so they will not fight over triggers.

</details>

<details>
<summary>Are these guides meant for internal notes or working logs?</summary>

No. These skills target specific deliverables or replies meant to be read right away. For internal records kept mainly for later reference, follow your project’s own documentation conventions.

</details>

## Uninstall

Remove the `<skill-name>` directory or symlink from your agent’s skills directory.

## Sources and copyright

Each reference file in the Explainer Guide lists its sources at the end with links where available online. The `sources/` directory mentioned there holds excerpts used locally to verify quotations and is kept out of the repository while reprint permission for some material remains unconfirmed. Quotations are brief and attributed to their original authors, and conversation examples have project names and environment details removed. Other styles rely on anonymized experience and constructed examples.

## Feedback and contributions

If you find a passage that is hard to follow, catch an over-correction or want to suggest another Chinese writing style, please [open an issue](https://github.com/MagicGeekSquad/agent-style-lab/issues).

## License

Original material in this repository is licensed under the [MIT License](LICENSE).
