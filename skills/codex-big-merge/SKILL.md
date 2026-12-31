---
name: codex-big-merge
description: "多会话并行开发时交接 PR，或由一个 Codex 集成、试合并、恢复多个 PR。Hand off parallel PRs, test them together, integrate a batch, or resume an interrupted merge."
---

# Codex Big Merge

## 开发交接

从用户能观察的行为找反例。模块本身正确、接入却可能出错时，让最小公共接口回归随本次 PR 提交，兼容其他模块仍在开发的状态。

尽量一次提交完整改动，保留必需检查。用已有 PR 说明验证了什么、怎么验证，还有哪些行为要合起来验。

## 集成

一批只由一个会话写入。按授权和仓库规则，复用有效检查，从用户视角验证目标分支上的组合行为。选择总成本最低的交付方式，有明确收益再另开 PR。

保护其他会话、源分支和未提交工作，隔离不可信代码与凭据。中断后先查远端与在途操作，再继续未完成的部分。逐项核实实际提交、行为和对应的检查。
