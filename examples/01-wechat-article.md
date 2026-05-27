# 示例 1：公众号文章草稿

## 原文

```
今天聊聊我用ChatGPT和Claude写代码的一些心得。先说背景:我是个python和typescript全栈,平时主力写后端API,最近半年开始重度依赖AI辅助编程。

用下来Claude在长上下文(超过50k tokens)的代码任务里明显比gpt4稳定,尤其是改老代码、重构这种活,Claude会先把整个文件读一遍再动手,而ChatGPT经常上来就猜.但ChatGPT在写新功能、出demo的时候更快.

我的工作流大概是这样:debug用Claude,出原型用ChatGPT,写文档两个都用但更喜欢Claude的中文输出.费用上Claude pro一个月20刀,GPT plus也是20刀,我两个都订了,加起来40刀/月,对独立开发者来说不算贵.
```

## 处理后

```
今天聊聊我用 ChatGPT 和 Claude 写代码的一些心得。先说背景：我是个 Python 和 TypeScript 全栈，平时主力写后端 API，最近半年开始重度依赖 AI 辅助编程。

用下来 Claude 在长上下文（超过 50k tokens）的代码任务里明显比 GPT-4 稳定，尤其是改老代码、重构这种活，Claude 会先把整个文件读一遍再动手，而 ChatGPT 经常上来就猜。但 ChatGPT 在写新功能、出 demo 的时候更快。

我的工作流大概是这样：debug 用 Claude，出原型用 ChatGPT，写文档两个都用但更喜欢 Claude 的中文输出。费用上 Claude Pro 一个月 20 刀，GPT Plus 也是 20 刀，我两个都订了，加起来 40 刀/月，对独立开发者来说不算贵。
```

## 修改清单（节选）

- `用ChatGPT和Claude` → `用 ChatGPT 和 Claude` ← 规则 1：中英文空格
- `背景:` → `背景：` ← 规则 4：全形冒号
- `python和typescript` → `Python 和 TypeScript` ← 规则 5：专名大小写
- `(超过50k tokens)` → `（超过 50k tokens）` ← 规则 2 + 规则 4
- `gpt4` → `GPT-4` ← 规则 5：专名大小写
- `Claude pro` → `Claude Pro` ← 规则 5
- `GPT plus` → `GPT Plus` ← 规则 5
- 全文半形逗号 `,` → 全形 `，` ← 规则 4
- 全文半形句号 `.` → 全形 `。` ← 规则 4

适合本 skill 的典型场景：内容创作者把草稿粘进来过一遍排版。
