> [中文](README.md) · [English](README.en.md)

# chinese-copywriting-skill

A Claude Code skill that proofreads Chinese typography per sparanoid's [Chinese Copywriting Guidelines](https://github.com/sparanoid/chinese-copywriting-guidelines).

It turns:

```
今天用ChatGPT写了篇关于macos的文章,花了30分钟,效果还不错!
```

into:

```
今天用 ChatGPT 写了篇关于 macOS 的文章，花了 30 分钟，效果还不错！
```

with a change list annotating which rule each edit applies.

## Install

```bash
cd ~/.claude/skills
git clone https://github.com/snowmays/chinese-copywriting-skill.git
```

Restart Claude Code.

## Use

Ask Claude in a conversation:

> Please format this following the Chinese copywriting guidelines: …

Casual phrasings work too — "tidy up the typography here" and similar will trigger the skill.

## What it fixes

1. **Space between Chinese and Latin characters** — `用ChatGPT` → `用 ChatGPT`
2. **Space between Chinese characters and digits** — `花了30分钟` → `花了 30 分钟`
3. **Space between digits and units** — `10MB` → `10 MB` (`90°`, `15%` excepted)
4. **Full-width punctuation in Chinese contexts** — `, . ! ?` → `，。！？`
5. **Proper-noun capitalization** — `macos`, `iphone`, `wifi6` → `macOS`, `iPhone`, `Wi-Fi 6`
6. **No repeated punctuation** — `!!!` → `！`

Code blocks, URLs, and file paths are left untouched. Full rule documentation lives in the upstream repo [sparanoid/chinese-copywriting-guidelines](https://github.com/sparanoid/chinese-copywriting-guidelines).

See `examples/` for before/after samples on a few typical inputs.

## Credits

Rules from [sparanoid/chinese-copywriting-guidelines](https://github.com/sparanoid/chinese-copywriting-guidelines) (MIT, © 2023 Sparanoid, Inc.). This repo adapts those rules into a Claude Code skill.

## License

MIT ([`LICENSE`](./LICENSE)) — for the skill implementation.
The original rule documentation belongs to Sparanoid, Inc. — see [`LICENSE-ORIGINAL`](./LICENSE-ORIGINAL).
