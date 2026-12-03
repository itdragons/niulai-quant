---
name: sync-upstream
description: 查看 niulai-quant 的上游更新、对比当前版本，或在用户确认后将上游合入本地 drg。
---

# 对比上游并同步到 drg

## 对比

1. 执行 `git fetch upstream`，记录 `upstream/main` 的 SHA。对比阶段留在当前分支，保留暂存区和工作区。拉取失败时报告错误，若使用缓存则注明其 SHA 和时效限制。
2. 按请求选基准。问上游最近改了什么，用本地 `main`。问与当前版本的差异，用 `HEAD`，注明对比的是已提交内容。准备合并时，以 `drg` 为目标补齐对比。
3. 报告基准和上游的分支名与 SHA，汇总上游独有提交及影响。对比当前版本或 `drg` 时，同时列出本地独有改动，并从共同祖先分别检查两侧文件差异，指出重叠文件和可能受影响的定制。查看请求到此结束。准备合并时，报告待合入的上游 SHA 和目标 `drg` SHA，等待用户确认这对版本。

## 合并

1. 收到确认后，检查工作区干净且没有进行中的 Git 操作。重新执行 `git fetch upstream`。拉取失败则暂停。若 `upstream/main` 或 `drg` 的 SHA 与已确认版本不同，更新对比并等待重新确认。
2. 在切换分支前，用 `git merge-base --is-ancestor main <已确认的上游 SHA>` 检查本地 `main` 能否快进。若 `main` 有独有提交，报告历史差异并暂停。检查通过后，切到 `main` 并执行 `git merge --ff-only <已确认的上游 SHA>`。
3. 切到 `drg`，执行 `git merge --signoff --no-edit <已确认的上游 SHA>`。发生冲突时保留合并现场，报告冲突文件和内容。
4. 验证原 `drg` 提交和已确认的上游提交都在合并后 `drg` 的历史中。报告最终 SHA、`git status -sb` 和相对跟踪引用 `origin/drg` 的状态。推送需单独授权。
