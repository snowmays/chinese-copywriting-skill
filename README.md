# chinese-copywriting-skill

一个 [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills)，按「中文文案排版指北」规则对中文文本做排版校对。

[English version below](#english)

---

## 这是什么

把中英混排的中文文本做排版校对：在该加空格的地方加空格、把半形标点改为全形、规范常见专有名词的大小写。

**输入：**
```
今天用ChatGPT写了篇关于macos的文章,花了30分钟,效果还不错!
```

**输出：**
```
今天用 ChatGPT 写了篇关于 macOS 的文章，花了 30 分钟，效果还不错！
```

附带修改清单，标注每处改动对应的规则。

## 覆盖的规则

1. 中文与英文之间加空格
2. 中文与数字之间加空格
3. 数字与单位之间加空格（度数、百分比除外）
4. 中文上下文使用全形标点
5. 常见专有名词大小写规范（iOS / macOS / GitHub / Wi-Fi 等）
6. 不重复使用标点（`！！！` → `！`）

代码块、URL、文件路径默认不修改。

## 安装

把仓库 clone 到 `~/.claude/skills/`：

```bash
cd ~/.claude/skills
git clone https://github.com/<your-username>/chinese-copywriting-skill.git
```

或者下载 zip 解压到该目录。重启 Claude Code 后生效。

## 使用

在 Claude Code 对话中：

> 帮我按中文排版指北格式化这段：
> 今天用ChatGPT写了篇文章...

Claude 会识别意图、调用本 skill。常见触发措辞：「格式化」「排版」「按指北检查」「整理一下这段文字的排版」等。

## 适用与不适用

**适用：** 已有中文文本的排版校对、中英混排的格式化。

**不适用：**
- 改写内容、调整文风（用其他写作类 skill）
- 生成新内容
- 纯英文文本

## 致谢

规则体系来自 [sparanoid/chinese-copywriting-guidelines](https://github.com/sparanoid/chinese-copywriting-guidelines)（MIT, © 2023 Sparanoid, Inc.）。本仓库是把该规则改写为 Claude Code skill 形态的衍生作品。

## License

- 本 skill 的实现以 MIT 协议发布（见 [`LICENSE`](./LICENSE)）
- 原始规则文档版权归 Sparanoid, Inc. 所有（见 [`LICENSE-ORIGINAL`](./LICENSE-ORIGINAL)）

## 相关项目

如果需要命令行 / CI 集成版本（非 Claude skill 形态）：

- [autocorrect](https://github.com/huacnlee/autocorrect) — Rust 实现，支持命令行、编辑器插件、GitHub Action
- [pangu.js](https://github.com/vinta/pangu.js) — JavaScript 实现
- [pangu.py](https://github.com/vinta/pangu.py) — Python 实现

---

<a id="english"></a>

# chinese-copywriting-skill (English)

A [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that applies the "Chinese Copywriting Guidelines" to proofread Chinese text typography.

## What it does

Proofreads Chinese text that contains mixed Chinese-English content: inserts spaces where required, converts half-width punctuation to full-width in Chinese contexts, and normalizes common proper-noun capitalization.

**Input:**
```
今天用ChatGPT写了篇关于macos的文章,花了30分钟,效果还不错!
```

**Output:**
```
今天用 ChatGPT 写了篇关于 macOS 的文章，花了 30 分钟，效果还不错！
```

A list of changes is included, each annotated with the rule it applied.

## Rules covered

1. Space between Chinese and Latin characters
2. Space between Chinese characters and digits
3. Space between digits and units (except `°` and `%`)
4. Full-width punctuation in Chinese contexts
5. Capitalization of common proper nouns (iOS / macOS / GitHub / Wi-Fi, etc.)
6. No repeated punctuation (`!!!` → `!`)

Code blocks, URLs, and file paths are left unchanged.

## Installation

Clone the repository into `~/.claude/skills/`:

```bash
cd ~/.claude/skills
git clone https://github.com/<your-username>/chinese-copywriting-skill.git
```

Or download the zip and extract it there. Restart Claude Code to load the skill.

## Usage

In a Claude Code conversation:

> Please format this paragraph following the Chinese copywriting guidelines:
> 今天用ChatGPT写了篇文章...

Claude will recognize the intent and invoke the skill. Common trigger phrases include "格式化", "排版", "按指北检查", or asking to "tidy up the typography" of a given text.

## Scope

**Use it for:** Typography proofreading of existing Chinese text, formatting mixed Chinese-English content.

**Don't use it for:**
- Rewriting content or adjusting tone (use other writing skills)
- Generating new content
- English-only text

## Acknowledgements

The rule set is taken from [sparanoid/chinese-copywriting-guidelines](https://github.com/sparanoid/chinese-copywriting-guidelines) (MIT, © 2023 Sparanoid, Inc.). This repository is a derivative work that adapts those rules into a Claude Code skill.

## License

- The skill implementation is released under MIT (see [`LICENSE`](./LICENSE))
- The original rule documentation belongs to Sparanoid, Inc. (see [`LICENSE-ORIGINAL`](./LICENSE-ORIGINAL))

## Related projects

If you need a command-line / CI implementation (not in Claude skill form):

- [autocorrect](https://github.com/huacnlee/autocorrect) — Rust implementation; CLI, editor plugins, GitHub Action
- [pangu.js](https://github.com/vinta/pangu.js) — JavaScript implementation
- [pangu.py](https://github.com/vinta/pangu.py) — Python implementation
