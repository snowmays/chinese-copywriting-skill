# 示例 2：带代码块的 Markdown 文档

展示 skill 对代码块、inline code、URL 的边界保护。

## 原文

````markdown
## 安装autocorrect

在Windows上用Scoop安装autocorrect非常简单,只需要2步:

1.先装Scoop(如果没装),在PowerShell里跑:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
irm get.scoop.sh | iex
```

2.然后装autocorrect:

```
scoop install autocorrect
```

验证装好了用 `autocorrect --version` 命令,正常会输出版本号(比如`2.13.3`).

安装包大概15MB左右,下载速度取决于你的网络,我这边大概30秒装完.官方仓库地址:https://github.com/huacnlee/autocorrect ,如果有问题可以去issue区提.
````

## 处理后

````markdown
## 安装 autocorrect

在 Windows 上用 Scoop 安装 autocorrect 非常简单，只需要 2 步：

1. 先装 Scoop（如果没装），在 PowerShell 里跑：

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
irm get.scoop.sh | iex
```

2. 然后装 autocorrect：

```
scoop install autocorrect
```

验证装好了用 `autocorrect --version` 命令，正常会输出版本号（比如 `2.13.3`）。

安装包大概 15 MB 左右，下载速度取决于你的网络，我这边大概 30 秒装完。官方仓库地址：https://github.com/huacnlee/autocorrect ，如果有问题可以去 issue 区提。
````

## 关键边界行为

- 两段 ` ``` ` 包裹的代码块内部**逐字保留**
- inline code（`` `autocorrect --version` ``、`` `2.13.3` ``）内部**未改动**
- URL `https://github.com/huacnlee/autocorrect` **完整保留**
- 仅修改正文：加空格、半形→全形标点、`15MB` → `15 MB`（规则 3：数字与单位空格）

适合本 skill 的典型场景：技术博客、产品文档、README 排版。
