> [中文](README.md) · [English](README.en.md)

# chinese-copywriting-skill

按「[中文文案排版指北](https://github.com/sparanoid/chinese-copywriting-guidelines)」规则做中文排版校对的 Claude Code skill。

把：

```
今天用ChatGPT写了篇关于macos的文章,花了30分钟,效果还不错!
```

改成：

```
今天用 ChatGPT 写了篇关于 macOS 的文章，花了 30 分钟，效果还不错！
```

并附一份修改清单，标注每处改动对应的规则。

## 安装

```bash
cd ~/.claude/skills
git clone https://github.com/snowmays/chinese-copywriting-skill.git
```

重启 Claude Code 后生效。

## 使用

在对话里直接说：

> 帮我按中文排版指北格式化这段：……

也可以用更随意的措辞，比如「这段中英混排看着难受帮我处理一下」。Claude 会识别意图并调用本 skill。

## 处理哪些规则

1. **中英文之间加空格** — `用ChatGPT` → `用 ChatGPT`
2. **中文与数字之间加空格** — `花了30分钟` → `花了 30 分钟`
3. **数字与单位之间加空格** — `10MB` → `10 MB`（`90°`、`15%` 例外）
4. **中文上下文用全形标点** — `, . ! ?` → `，。！？`
5. **专有名词大小写** — `macos`、`iphone`、`wifi6` → `macOS`、`iPhone`、`Wi-Fi 6`
6. **不重复标点** — `!!!` → `！`

代码块、URL、文件路径默认不动。完整规则细节见原仓库 [sparanoid/chinese-copywriting-guidelines](https://github.com/sparanoid/chinese-copywriting-guidelines)。

`examples/` 目录下有几份典型场景的 before/after 实例。

## 致谢

规则体系来自 [sparanoid/chinese-copywriting-guidelines](https://github.com/sparanoid/chinese-copywriting-guidelines)（MIT, © 2023 Sparanoid, Inc.）。本仓库把这套规则改写为 Claude Code skill。

## License

MIT（[`LICENSE`](./LICENSE)）— 本 skill 的实现部分。
原始规则文档版权归 Sparanoid, Inc.，见 [`LICENSE-ORIGINAL`](./LICENSE-ORIGINAL)。
