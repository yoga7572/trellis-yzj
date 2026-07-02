# trellis-yzj — 个人 Trellis 模板仓

Trellis 自定义 registry（官方 `-r` 通道），固化 yzj 范本工作流。
配套完整调优 SOP 见 `~/.claude/TRELLIS-TUNING-SOP.md`。

## 用法

### 新项目初始化（⑦ 工作流一步到位）

```bash
cd <新项目>          # 根目录必须有 .git
trellis init --claude --codex -r git@github.com:yoga7572/trellis-yzj --workflow yzj-native -y
# 然后跑七步 SOP 的其余六步（①②④⑤⑥ 自动 + ③ 手跑）：
python3 ~/.claude/scripts/apply-trellis-sop.py --apply <新项目路径>
```

⚠️ registry 源必须写 `git@github.com:` SSH 形式（本机 GitHub HTTPS 断，
SSH 形式触发 trellis 的 preferGit 路径 = shallow clone 走 ~/.ssh/config 别名）。

### 已有项目切换工作流

```bash
cd <项目>
trellis workflow yzj-native -r git@github.com:yoga7572/trellis-yzj
```

## 关键机制（源码坐实，0.6.5）

- **非 native 的 workflow id 会从 `.template-hashes.json` 移除**（user-managed
  契约，`workflow-resolver.js:24`）→ `trellis update` 永不覆盖 yzj-native。
- registry 只支持 `type: "workflow"`（workflow.md）和 `type: "spec"`（spec 模板）
  两类；hooks/skills/config 的调优仍由 apply-trellis-sop.py 负责。

## 维护

- `workflows/yzj-native.md` 改动后 push，即对所有后续 init 生效（已 init 的项目
  不自动跟随，需重跑 `trellis workflow yzj-native -r ...`）。
- trellis 大版本升级后：拿新 native 模板 diff 一次，把上游改进合回 yzj-native
  （保持 3.4 plan-only 段不动）。
- 以后要加 spec 骨架模板：在 `index.json` 增加 `type: "spec"` 条目，
  path 指向仓内目录，用 `trellis init -t <id> -r ...` 消费。
