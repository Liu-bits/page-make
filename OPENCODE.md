# OPENCODE.md — opencode 专用规则

> **适用范围**：本文件只对 **opencode** 这个 harness 生效。
> 其他 harness（Claude Code、Codex、Cursor、GitHub Copilot 等）**忽略本文件**，
> 它们的唯一最高优先级规则是 `AGENTS.md`。

## 0. 优先级（对 opencode）

1. **完全遵从 `AGENTS.md`**——除本文件明确覆盖的条款外，AGENTS.md 的所有规则继续有效。
2. 本文件的规则**只对 opencode 生效**；此覆盖关系由用户明确授权。对 opencode 而言，
   以下新规则的优先级**高于** `AGENTS.md`；`AGENTS.md` §0 中「最高优先级」这一声明本身不适用于 opencode。
3. 对其他 harness，`AGENTS.md` 始终是最高优先级，本文件不适用。

## 1. 强制工作分支：`opencode-using`（覆盖 AGENTS.md §0 中的分支流程条款，即 §0.1）

opencode 的**所有**开发活动必须在 `opencode-using` 分支上进行：

- 改代码、写文档、改配置
- 本地测试、CI/CD 验证
- 提交（commit）
- 构建、打包等一切操作

**禁止**直接在 `debug` 或 `main` 分支上改代码、提交或跑测试。

## 2. 严格流程（基于 AGENTS.md，分支顺序按本文件调整）

1. 在 `opencode-using` 上完成改动 → 本地全量测试全绿（AGENTS.md §5）
2. **必须让子代理检查**（见 §3），修正所有发现的问题后重跑测试
3. 验证通过后，在 `opencode-using` 上执行 `git push origin HEAD:debug`（快进推送到 `debug`，
   不在本地切到 `debug`、不额外 commit）；若非快进则先 `git fetch origin debug && git rebase origin/debug` 再推
4. 等 `debug` 的 CI 三个 job（backend-test / ios-build / ipa）**全绿**
5. 再合并到 `main` 并推送：`git checkout main && git merge origin/debug && git push origin main`
   （用 `origin/debug` 而非本地 `debug`——第 3 条的快进推送不会更新本地 `debug` 分支；触发部署）
6. 按 AGENTS.md §0 完成 IPA 替换、通知用户去 ModelScope 控制台部署
7. 全程简体中文、中文 commit message、同步更新 `.agent/` 索引与日志

## 3. 子代理检查（落实 AGENTS.md §0.11，并把其中 code-reviewer 审查由「仍然使用」提升为「每次必做」）

**每一次完成代码改动后，必须让子代理（`code-reviewer`）审查**，不得省略：

- 实现仍由主 Agent 亲自完成（不让子代理写代码）
- 提交前必须经过 `code-reviewer` 审查，并修正其发现的所有问题
- 子代理结论不能替代主 Agent 的独立验证；它说「修好了」要自己复核一遍

## 4. 其余规则

AGENTS.md 的所有其他条款（登录、配额、路径、安全、测试套件、CI/CD、已知坑等）继续完全适用；本文件未覆盖处，一律以 `AGENTS.md` 为准。
