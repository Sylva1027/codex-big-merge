# codex-big-merge

[English](README.md) · [下载安装包](https://github.com/Sylva1027/codex-big-merge/releases/latest/download/codex-big-merge.zip)

**多个 Codex 会话并行开发，一个会话负责合并。**

几个 PR 单独测试都通过，合在一起却可能出错。这个技能让 Codex 在合并前一起测试，并复用仍然有效的检查结果，少跑重复的 CI。

## 安装

把这句话发给 Codex 即可。

```text
请从 https://github.com/Sylva1027/codex-big-merge 安装 skills/codex-big-merge，让所有项目都能用。
```

## 三个用法

**1. 开发完，留下交接说明。** 在每个开发会话的需求后加一句。

```text
用 $codex-big-merge 开 PR，写清楚测过什么、合在一起还要测什么。
先别合并，把链接发给我。
```

**2. 合并前，先在本地试一遍。** 已经有 PR 就从这里开始。把编号和分支名换成你的。

```text
用 $codex-big-merge 在本地试着把 #12 和 #15 合到 main。
一起测试，告诉我有没有问题。不要改动远端。
```

**3. 确认后，正式合并。** 只发给一个会话。

```text
用 $codex-big-merge 把 #12 和 #15 合入 main。
先确认两个功能一起用也正常，等必需的检查和审批都通过后再合并。
最后核对结果，把链接发给我。
```

[实验与精简过程](docs/experiments.zh-CN.md) · [MIT 许可证](LICENSE)
