# trellis-yzj — 个人 Trellis 模板仓

A personal workflow template for [Trellis](https://github.com/mindfold-ai/Trellis): the AI plans the commits, and a person reviews the diff and commits.

Trellis 自定义 registry（官方 `-r` 通道），固化 yzj 范本工作流。

## 来源与授权

- `workflows/yzj-native.md` 改自 [mindfold-ai/Trellis](https://github.com/mindfold-ai/Trellis) 0.6.5 的 native 工作流模板，上游授权为 AGPL-3.0。
- 相对上游的改动（2026-07-02、07-03）：
  - Phase 3.4 改为 plan-only：AI 只给出 commit 分组计划，人工 review diff 后自行提交；唯一例外是精确暗语「代提交」。
  - 验收清单 flip-only：执行中只能把 `[ ]` 勾成 `[x]` 并附证据，不能删改条目；收尾时逐条核对。
- 本仓同样以 AGPL-3.0 发布，全文见 [LICENSE](LICENSE)。

## 用法

### 新项目初始化（2026-07-03 端到端实测通过的两步式）

```bash
cd <新项目>          # 根目录必须有 .git
trellis init --claude --codex -y
trellis workflow -t yzj-native -m git@github.com:yoga7572/trellis-yzj -f
```

本仓只提供工作流模板。hooks、skills、config 的调优我用一份本机脚本做，不在本仓内。

⚠️ 两个实测坑：
- registry 源必须写 `git@github.com:` SSH 形式（本机 GitHub HTTPS 断，SSH 形式
  触发 trellis 的 preferGit 路径 = shallow clone 走本机 SSH 配置里的别名）。
- **不要**在 `init -y` 时直接挂 `-r`：init 会把 registry 当 spec 模板市场，
  非交互模式下强制要求 `--template <id>`，而本仓只有 workflow 模板，必报错。
  workflow 拉取走 `trellis workflow -t <id> -m <源>` 子命令。

### 已有项目切换工作流

```bash
cd <项目>
trellis workflow -t yzj-native -m git@github.com:yoga7572/trellis-yzj
```
（不加 `-f` 时改过的 workflow.md 会逐文件询问；换模板后该文件从
`.template-hashes.json` 移除，成为 user-managed，`trellis update` 永不覆盖——
临时目录实测验证过。）

## 关键机制（源码坐实，0.6.5）

- **非 native 的 workflow id 会从 `.template-hashes.json` 移除**（user-managed
  契约，`workflow-resolver.js:24`）→ `trellis update` 永不覆盖 yzj-native。
- registry 只支持 `type: "workflow"`（workflow.md）和 `type: "spec"`（spec 模板）
  两类；hooks/skills/config 的调优不在 registry 的范围内。

## 维护

- `workflows/yzj-native.md` 改动后 push，即对所有后续 init 生效（已 init 的项目
  不自动跟随，需重跑 `trellis workflow yzj-native -r ...`）。
- trellis 大版本升级后：拿新 native 模板 diff 一次，把上游改进合回 yzj-native
  （保持 3.4 plan-only 段不动）。
- 以后要加 spec 骨架模板：在 `index.json` 增加 `type: "spec"` 条目，
  path 指向仓内目录，用 `trellis init -t <id> -r ...` 消费。
