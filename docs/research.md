# 调研：各 Agent 的 Skills / 指令文件约定，以及现有工具

调研日期 2026-11-04。对应版本：Claude Code 2.1.318、Codex CLI 0.164.0、OpenCode 1.19.4、Gemini CLI 0.66.0（Gemini CLI 读的是 npm 包源码）。

标记约定：**[已验证]** 指对照了官方文档、对应版本的源码，或在隔离环境（假 HOME / 假 CODEX_HOME）里实测过；**[假设]** 指推断，还没有证据。

---

## 1. Claude Code 2.1.318

### Skills
| 位置 | 作用域 | 说明 |
|---|---|---|
| `/Library/Application Support/ClaudeCode/.claude/skills` | 企业 | 优先级最高 [已验证 docs] |
| `~/.claude/skills/<name>/SKILL.md` | 个人 | 只扫一层；`synced/` 是保留名（claude.ai 同步） [已验证 docs] |
| `.claude/skills/` | 项目 | 从启动目录一直往上找到 repo 根；子目录里的 `.claude/skills` 在读写该目录文件时懒加载 [已验证 docs] |
| 插件 `<installPath>/skills/` | 插件 | 以 `/plugin:skill` 命名空间调用；由 `installed_plugins.json` + settings 的 `enabledPlugins` 决定是否生效 [已验证 实机] |

- 同名时：企业 > 个人 > 项目。**个人（全局）技能压过项目技能**，这一点和其他 Agent 相反 [已验证 docs]。
- **不读 `~/.agents/skills`**，也不读 `.agents/`：docs 写明不读；实测只放在 `~/.agents/skills` 里的技能确实不出现在技能列表中 [已验证 docs + 二进制 + 实测]。
- 符号链接的技能目录会跟随，多个链接指向同一目标只加载一次；断链静默跳过 [已验证 实测：约 80 个链接全部生效，其中的断链被跳过且没有任何提示]。
- Frontmatter 字段全部可选，`name` 缺省为目录名；目录名和 `name` 都能用来调用 [已验证 docs]。
- **不删除就隐藏一个技能**：settings 里的 `skillOverrides: {"name": "on" | "name-only" | "user-invocable-only" | "off"}`，用户、项目、local 三层 settings 都能写；对插件技能无效 [已验证 docs]。另有权限规则 `Skill(name)` deny。

### 指令文件（全部拼接，从宽到窄）
1. 托管策略 `/Library/Application Support/ClaudeCode/CLAUDE.md`
2. `~/.claude/CLAUDE.md`，以及 `~/.claude/rules/**/*.md`（启动时加载）
3. 从 repo 根到启动目录，每层依次读 `CLAUDE.md` 或 `.claude/CLAUDE.md`，再读 `CLAUDE.local.md`；`.claude/rules/**/*.md` 里不带 `paths` 的规则也在启动时加载
4. 子目录的同类文件按需加载

- `@path` 导入最多 4 跳 [已验证 docs]。
- **AGENTS.md（v2.1.277 起）**：默认模式下，只有当前目录及其上层都没有 `CLAUDE.md` / `.claude/CLAUDE.md` / `CLAUDE.local.md` 时才读 `AGENTS.md`；用户级 CLAUDE.md 和 rules 不参与这个判断 [已验证 docs]。

> 对 Kitfold 的影响：如果在一个依赖 AGENTS.md 的仓库里新建 `CLAUDE.local.md`，Claude 就不再读 AGENTS.md。所以 Kitfold 把 Claude 的 Profile 写进 `.claude/rules/kitfold.md`（全局是 `~/.claude/rules/kitfold.md`）：启动即加载、只有 Claude 读、不影响 AGENTS.md 的回退逻辑。

## 2. Codex CLI 0.164.0

### Skills [全部已验证：`openai/codex@rust-v0.164.0` 源码 + 假 CODEX_HOME 实测]
| 位置 | 说明 |
|---|---|
| 仓库 `.codex/skills` | 从项目根到 cwd 的每一层；**项目未被信任时也会加载** |
| 仓库 `.agents/skills` | 从 cwd 往上到项目根（项目根由 `project_root_markers` 判定，默认 `.git`） |
| `$CODEX_HOME/skills` | 源码注释称 deprecated，但 0.164 仍然加载；**只有 Codex 读** |
| `~/.agents/skills` | 用户级共享目录 |
| `$CODEX_HOME/skills/.system` | 内置技能，每次启动重写 |
| `/etc/codex/skills` | 管理员 |
| 插件 `skills/` | 重命名为 `plugin:skill` |

- 递归最深 6 层：技能内部嵌套的 `SKILL.md` 会被当成另一个技能。
- 目录符号链接会跟随，**但符号链接形式的 `SKILL.md` 文件会被跳过**，所以只能链接整个目录。
- 按真实 SKILL.md 路径去重：同一目标被两处链接只出现一次；**不同路径的同名技能会都列出来**。
- `description` 必填；`name` 可选，缺省取目录名（链接时取目标目录名）。
- **隐藏一个技能**：`[[skills.config]]`，用 `path = "…/SKILL.md"`（或 `name`）加 `enabled = false`。**只在 `$CODEX_HOME/config.toml` 里生效**，写在项目 `.codex/config.toml` 里会被忽略。实测一台机器上有 65 条这样的条目，其中只有 5 条指向仍然存在的技能。

### 指令文件 [已验证]
- 全局：`$CODEX_HOME/AGENTS.override.md`（非空时）否则 `AGENTS.md`。
- 项目：从项目根到 cwd，每层取第一个存在的 `AGENTS.override.md` > `AGENTS.md` > `project_doc_fallback_filenames`，根在前拼接，总上限 `project_doc_max_bytes`（默认 32 KiB）。
- 不读 CLAUDE.md，除非把它加进 fallback 列表。
- 注意：Codex 自己的 "profiles"（`--profile <name>` → `<name>.config.toml`）只管模型、沙箱这类设置，和 Kitfold 的 Profile 不是一回事。

## 3. OpenCode 1.19.4

### Skills [已验证：`sst/opencode@v1.19.4` 源码 + 实机 `opencode debug skill`]
扫描顺序：`~/.claude/skills` → `~/.agents/skills` → 从 cwd 到 worktree 根每层的 `.claude/skills`、`.agents/skills` → 每个配置目录下的 `skill(s)/`（`~/.config/opencode`、各层 `.opencode/`、`~/.opencode`、`$OPENCODE_CONFIG_DIR`）→ 配置里的 `skills.paths[]`、`skills.urls[]`。

- **会读 Claude Code 的技能目录**；`OPENCODE_DISABLE_CLAUDE_CODE_SKILLS` 或 `OPENCODE_DISABLE_CLAUDE_CODE` 设为真值时不读，全局的 `~/.claude/skills` 和项目里的 `.claude/skills` 都不读。真值是 `1`、`true`、`yes`、`on`、`y`；`0`、`false`、`no`、`off`、`n` 为假；其他值（包括空串、大写的 `FALSE`）直接报错退出（2026-11-05 在沙盒 HOME 里用 `opencode debug skill` 实测）。Kitfold 按同样的规则判断，但只能看到它自己进程里的环境变量。
- **只按名字去重，最后解析到的赢**。解析是并发的，所以哪份胜出不可预测。实测一台机器上有 77 个名字同时出现在 `~/.claude/skills` 和 `~/.agents/skills`。
- 递归扫描所有子目录，`references/` 里的 SKILL.md 也会变成独立技能（实测一个技能的 `references/` 里带出了 3 个）。
- 必须有 `name`，否则丢弃；`description` 可选。文档要求的命名规则在代码里并未强制。
- **隐藏一个技能**：opencode.json 里的 `permission.skill: {"<pattern>": "allow" | "ask" | "deny"}`，最后匹配的规则生效；全局、项目、单个 agent 都能写。

### 指令文件 [已验证]
- 全局：`~/.config/opencode/AGENTS.md`，**不存在时回退到 `~/.claude/CLAUDE.md`**。
- 项目：从 cwd 到 worktree 根，找第一个出现的文件名（`AGENTS.md` > `CLAUDE.md` > `CONTEXT.md`），这条路径上该名字的所有文件都会读。
- opencode.json 的 `instructions[]` 支持 glob、绝对路径和 URL。

> 对 Kitfold 的影响：往 `~/.claude/CLAUDE.md` 写的内容会通过回退泄漏给 OpenCode；新建 `~/.config/opencode/AGENTS.md` 又会让 OpenCode 不再读 `~/.claude/CLAUDE.md`。两件事都必须在变更预览里明说。

## 4. Gemini CLI 0.66.0

geminicli.com 顶部写着："Gemini CLI was replaced by Antigravity CLI on June 18th, 2026"（针对免费和 Google One 用户）。

### Skills [已验证：`@google/gemini-cli-core@0.66.0` 源码]
优先级从低到高（后者覆盖前者，按 `name`）：内置 → 扩展 `<ext>/skills/` → `~/.gemini/skills` → `~/.agents/skills` → `<cwd>/.gemini/skills` → `<cwd>/.agents/skills`。

- 项目级只看启动目录，不往上找，而且只在受信任文件夹里生效。
- 只扫一层，`name` 和 `description` 都必填。
- 同名但路径不同（按未解析路径比较）会给出 "Skill conflict detected" 警告。当 `~/.gemini/skills/x → ~/.agents/skills/x` 和 `~/.agents/skills/x` 同时存在时就会触发 [推断]。
- **隐藏一个技能**：settings 的 `skills.disabled: [...]`，用户级和工作区级取并集。

### 指令文件 [已验证]
- `~/.gemini/GEMINI.md`；项目从启动目录往上到 `.git`，按 inode 去重（所以符号链接只加载一次）。
- `context.fileName` 是在 GEMINI.md 的基础上**追加**文件名，不是替换。
- `@import` 不支持 `~`，并且解析真实路径后必须仍在导入方的根目录内，所以不能 `@import` Kitfold 库里的文件。

---

## 5. 典型机器上的现状（这些正是 Kitfold 要解决的问题）

下面是一台装了约 80 个技能、同时用 `npx skills` 和 Magpie 的开发机：
- `~/.agents/skills` 由 `npx skills` 管理，但它的 lock 文件只记录了其中一小部分技能的来源。
- `~/.claude/skills` 几乎全是指向 `~/.agents/skills` 的链接，其中有断链，Claude Code 跳过时没有任何提示。
- OpenCode 通过 `~/.claude/skills` 和 `~/.agents/skills` 两个目录读到同一批技能，约 77 个名字重复。Gemini CLI 的情况类似。
- Codex 的 config.toml 里有几十条 `[[skills.config]] enabled = false`，大部分指向已删除的目录，已经过期。真正生效的几条从目录上完全看不出来。
- Codex 和 OpenCode 会把技能内部嵌套的 SKILL.md 当成独立技能。两个"技能合集"因此额外带进了二十多个技能。
- 第三方工具在 `~/.claude/CLAUDE.md` 里写了托管块，同时把技能链接给了多个 Agent。这些技能可能和用户自己写的规则相互冲突（比如规则禁止的服务，技能却在调用），只有把**实际生效**的配置放在一起看，才能发现。

## 6. 实测核对（2026-11-04）

在上述机器上用 `kitfold skills` 计算 OpenCode 会加载哪些技能，和 OpenCode 自己的 `opencode debug skill` 输出逐个比对：
- OpenCode 报告 102 个，Kitfold 算出其中的 101 个，没有多算。
- 唯一的差异是 `customize-opencode`，它是在代码里注册的内置技能，磁盘上没有对应文件。

Codex 的 3 条针对 `~/.agents/skills` 下技能的禁用、1 条针对内置技能的禁用，都在矩阵里正确显示为"被 Agent 自己的设置关闭"。

## 6.5 技能可见性分档（2026-12-10 复查）

Claude Code 的 `skillOverrides` 有四档。下表按“模型看得到 / 模型能自己调用 / 用户能直接调用”比较各 Agent **设置文件**里能写出哪几档（SKILL.md frontmatter 和技能目录里的文件不算，Kitfold 不改技能内容）：

| Agent | 设置 | 能写出的档位 | 备注 |
|---|---|---|---|
| Claude Code | `skillOverrides: {"名字": "on" \| "name-only" \| "user-invocable-only" \| "off"}` | 四档全有 | 按技能名逐个合并，managed > `--settings` > local > project > user；对插件技能无效 [已验证 docs + 2.1.341 二进制] |
| Codex | `[[skills.config]]` 的 `path` 或 `name` 加 `enabled` | on / off | 只认 `$CODEX_HOME/config.toml`。“模型看不到、用户仍能 `$name`”只能靠技能目录里的 `agents/openai.yaml` 的 `policy.allow_implicit_invocation: false`，config.toml 里没有 [已验证源码 bd88bcf] |
| OpenCode | V1 `permission.skill`；V2 `permissions` 数组（`action: "skill"`）和 `policies`（`skill.use`） | on / off | `ask` 是调用前的确认，不是可见性档位。V2 源码里 `deny` 只拦模型，用户 `@技能` 仍可附加，接近 user-only，未实测；彻底关闭要用 `policies` [源码 b01939d，未实测] |
| Gemini CLI | `skills.disabled` | on / off | 各层取并集，上层关掉的项目里开不回来 [已验证源码] |
| CodeBuddy Code | `skillOverrides`，四个值同 Claude Code（v2.131.0 起） | 四档 | `user-invocable-only` 和 Claude 不同：模型看不到，但按名字仍能调用。Kitfold 还没写它的设置 [已验证 docs] |
| Copilot CLI / Qwen Code / Trae | `disabledSkills` / `skills.disabled` / `skill-config.json` | on / off | 前两者取并集 |

> 对 Kitfold 的影响：`name-only` 和 `user-invocable-only` 目前只对 Claude Code 写入（`SkillDisableMechanism.visibilityLevels`）。对其他 Agent，这两档按 on 处理并提示。CodeBuddy 以后补上原生开关时可以直接支持四档，但要说明它的 `user-invocable-only` 语义不同。

## 7. 现有工具

| 工具 | 真相来源 | 部署方式 | 作用域 | 指令文件 | 外部修改 | 预览/撤销 |
|---|---|---|---|---|---|---|
| Magpie (yetone, Go+Wails) | `~/.config/magpie/library` + `library.json` | 绝对符号链接 / 带标记的副本；CLAUDE.md 托管块（带 hash） | 按 Agent；项目只支持技能 | **只有一套**全局指令 | 回收到库；更新时拒绝覆盖 | 每次变更备份，保留 30 份 |
| vercel `skills` CLI | `~/.agents/skills` + lock | 相对链接，失败就复制 | 全局/项目 | 无 | 覆盖 | 无 |
| cc-switch (Tauri) | `~/.cc-switch` + SQLite | 链接，失败就复制 | 只有全局 | **整文件覆盖**，每个 App 一份 | 切换前回收 | 备份 |
| ruler / rulesync | `.ruler/` / `.rulesync/` | 生成后覆盖 | 项目 | 所有 Agent 同一份 / 按 target | `.bak` / 无 | dry-run |
| skillshare | `~/.config/skillshare` | 链接/复制/@import | 全局/项目 + 过滤 | import/块/链接 | 当作"本地覆盖"保留 | 备份 + 回收站 |

**值得借鉴**
- Magpie 和 skillshare 的所有权账本：只拿回自己写过的东西。
- 托管块里带 hash，用来检测外部修改。
- Agent 本来就读共享目录时，不再给它重复链接。
- 先 dry-run 再收编；不认识的目录一律保留。
- `.git/info/exclude` 托管块。
- skillshare 的上下文 token 分析。
- rulesync 的 `--check` 漂移检测。

**要做得更好**
- **隔离**：cc-switch #4407 说明，技能放在共享目录时，"对某个 Agent 关闭"会静默失效。Kitfold 对"哪个 Agent 读哪个目录"建模，做不到隔离时直接告诉用户原因和办法。
- **实际生效视图**：没有任何一个工具能回答"Codex 现在到底加载了什么、从哪来、被谁遮蔽、有没有超过 32 KiB"。
- **安全**：
  - 绝不整文件覆盖（cc-switch #7673）。
  - 绝不替换不认识的目录（skills CLI #1906）。
  - 写入前检查目标不是 Kitfold 自己的源文件，避免 Magpie #2349 那种自我回写，导致文件膨胀到 GB 级。
  - 写之前做前置条件检查，有操作日志，可以撤销。
- **Profile 可以分配给单个 Agent 和单个项目**：Magpie #4646 正在要这个能力。

**共存**
- `.skill-lock.json` 平时只读，用来标注技能来源。唯一的例外是在 Kitfold 里删除 skills CLI 装的技能：从清单里去掉它那一条，和 `npx skills remove` 一样。不去掉的话，`npx skills update` 会把清单里有、磁盘上没有的技能重新装回来（`src/update.ts`："a locked skill missing here is reinstalled"）。
  - 不直接调用 `npx skills remove -g`：它对全局技能做的就是删各 Agent 目录里的链接、删 `~/.agents/skills/<名称>`、去掉清单那一条（`src/remove.ts` `removeInstalledSkills`），前两件 Kitfold 自己就做，而且能撤销；`rm -rf` 删掉的目录撤销不回来。另外它要 Node 和网络（`npx` 会下载）、会发遥测、在 Agent 里运行会自动跳过确认，GUI 里调用也拿不到可预览的改动。
  - 和它保持一致的两处：清单路径跟随 `$XDG_STATE_HOME`（设了就是 `$XDG_STATE_HOME/skills/.skill-lock.json`，`src/skill-lock.ts` `getSkillLockPath`）；清单的键是安装时的原名，目录名是 `sanitizeName` 之后的（`ce:review` → `ce-review`），按处理后的名字匹配（`resolveSkillsToRemove`）。
- 认出 `<!-- magpie:begin -->` 等其他工具的托管块，不去碰。
- 链接到其他工具库里的技能，标注归属后保持不动。

---

## 8. 目录型 Agent（AgentCatalog，2026-11-10）

0.4.0 起，除了上面 4 个深入建模的 Agent，Kitfold 还认识约 70 个"用目录放技能"的 Agent，每个在 `Sources/KitfoldCore/Adapters/AgentCatalog+Specs.swift` 里占一行。起点是 skills CLI 的 Agent 清单（`vercel-labs/skills` 的 `src/agents.ts`），它只记录每个 Agent 的一个全局目录和一个项目目录，而且把读 `.agents/skills` 的都当成"通用 Agent"，漏掉了它们自己的目录和它们还会读的别人的目录。下面这些逐个对照了源码或官方文档 **[已验证]**；没核对的在界面里标为未验证。

### 会读别人目录的 Agent

| 目录（所属） | 还有谁读 |
|---|---|
| `~/.claude/skills` 和 `.claude/skills`（Claude Code） | Amp、Goose、Crush、Warp、Augment、fx、Kilo CLI；项目目录还有 Cline |
| `~/.codex/skills` 和 `.codex/skills`（Codex） | Warp、fx |
| `~/.config/opencode/skills`（OpenCode） | fx |
| `.opencode/skills`（OpenCode 项目） | Warp、fx |
| `~/.gemini/skills` 和 `.gemini/skills`（Gemini CLI） | Warp |
| `~/.factory/skills`（Droid） | Warp |
| `~/.config/agents/skills`（共享） | Amp、Goose、Crush |
| `~/.agents/skills`（共享） | 下表全部 15 个 |

所以给 Claude Code 链接一个技能时，装了 Amp、Goose 等的机器上它们也会加载，预览会提醒。能关掉的开关：Amp 的 `amp.skills.disableClaudeCodeSkills` / `disableGlobalAgentsSkills`；Kilo 的 `KILO_DISABLE_CLAUDE_CODE(_SKILLS)`、`KILO_DISABLE_EXTERNAL_SKILLS`（已建模为 `skippedWhen`）。

### 各 Agent 自己的目录（Kitfold 链接到第一个）

| Agent | 全局 | 项目 | 指令文件（Profile 写入） | 备注 |
|---|---|---|---|---|
| Amp | `~/.config/amp/skills` | 无（读 `.agents`、`.claude`） | `~/.config/amp/AGENTS.md` | 全局目录写死在 `~/.config`，不看 XDG；嵌套 5 层；name、description 必填 |
| Droid | `~/.factory/skills`、`~/.agent/skills` | `.factory/skills`、`.agent/skills` | `~/.factory/AGENTS.md` | `~/.agent` 只有 Droid 读；不读 `.claude`；`disabledSkills` 可隐藏单个技能（未实现写入） |
| Goose | `~/.config/goose/skills` | `.goose/skills` | `~/.config/goose/.goosehints` | 嵌套不限层数；`.agents` 排在自己目录前面 |
| Cline | `~/.cline/skills` | `.cline/skills`、`.clinerules/skills` | 无（全局规则在 `~/Documents`，避开） | `.agents` 优先；项目还读 `.claude` |
| Roo Code | `~/.roo/skills` | `.roo/skills` | 无 | 2026-05-15 停止开发 |
| Kilo Code | `~/.kilo/skills`、`~/.kilocode/skills`、`~/.config/kilo/skills` | `.kilo/skills`、`.kilocode/skills` | `~/.kilo/rules/kitfold.md` | 基于 OpenCode；VS Code 扩展默认不读 `.claude`，CLI 读 |
| Pi | `~/.pi/agent/skills` | `.pi/skills` | `~/.pi/agent/AGENTS.md` | 仓库已迁到 earendil-works/pi；description 必填 |
| Warp | `~/.warp/skills` | `.warp/skills` | 无 | 另读 10 个别家目录；`~/.warp` 卸载后还在，所以只认 Warp.app 或 `~/.warp_cli` |
| Zed | 无（只读 `.agents`） | 无 | `~/.config/zed/AGENTS.md` | 没法只给 Zed 一个技能 |
| Crush | `~/.config/crush/skills` | `.crush/skills` | `~/.config/crush/CRUSH.md` | 项目还读 `.cursor/skills`；同名时路径排序靠后的胜出 |
| Junie | `~/.junie/skills` | `.junie/skills` | `~/.junie/AGENTS.md` | |
| Augment | `~/.augment/skills` | `.augment/skills` | `~/.augment/rules/kitfold.md` | 1.x 预发布版基于 Pi，行为不同 |
| OpenHands | `~/.openhands/skills`、`microagents` | `.openhands/skills`、`.openhands/microagents` | 无 | 技能目录里多余的 `.md` 会被当成常驻提示 |
| Mistral Vibe | `~/.vibe/skills` | `.vibe/skills` | `~/.vibe/AGENTS.md` | |
| fx | `~/.fx/skills`（**不跟随链接**） | `.fx/skills`、`skills/` | `~/.fx/AGENTS.md` | 另读 OpenCode、Codex、Claude Code 的目录和 `~/.claw/skills`；PATH 上的 `fx` 常是 JSON 查看器，靠 `~/.fx` 判断 |

来源：各项目源码（Amp 发布包、`factory` droid 1.7.0、`block/goose@3cf3328`、`cline/cline@92b9f72`、`RooCodeInc/Roo-Code@b867ec9`、`Kilo-Org/kilocode@b69e4d6`、`earendil-works/pi@e8ec202`、`warpdotdev/warp@6511090`、`zed-industries/zed@0929d56`、`charmbracelet/crush@fedf5b8`、Junie CLI 3959.6、Augment 0.37.1、`OpenHands/software-agent-sdk@450a8af`、`mistralai/mistral-vibe@97e3135`、`vercel-labs/fx@59ba74a`）和各自的官方文档。

### IDE 类和国内的 Agent

| Agent | 自己的全局目录 | 自己的项目目录 | 还读 | Profile 写入 | 备注 |
|---|---|---|---|---|---|
| Cursor | `~/.cursor/skills` | `.cursor/skills` | `~/.agents`、`~/.claude`、`~/.codex` 及对应项目目录 | 项目 `.cursor/rules/kitfold.mdc`（`alwaysApply: true`） | 全局规则存在 App 里，没有文件；`~/.cursor/skills-cursor` 是内置技能；IDE 的 Third-Party Imports 开关可关掉别家目录，CLI 关不掉 |
| Devin（Devin Desktop + Devin for Terminal） | `~/.config/devin/skills`、`~/.codeium/windsurf/skills` | `.devin/skills`、`.windsurf/skills`、`.cognition/skills` | `~/.agents`、`~/.claude`、`~/.cursor`、`~/.copilot`，项目 `.cursor`、`.github` | `~/.devin/rules/kitfold.md`（`trigger: always_on`） | Windsurf 2026-06-02 改名 Devin Desktop，2026-09-08 去掉了 Cascade，和 Devin CLI 是同一个引擎；`read_config_from` 可关掉别家目录 |
| GitHub Copilot（CLI、VS Code） | `~/.copilot/skills`（`COPILOT_HOME`） | `.github/skills` | `~/.agents`，项目 `.agents`、`.claude` | `~/.copilot/copilot-instructions.md` | 1.0.36 起不再读 `~/.claude/skills`；`disabledSkills` 可隐藏单个技能（未实现写入） |
| Antigravity（App / IDE） | `~/.gemini/config/skills`，IDE 还读旧的 `~/.gemini/antigravity/skills` | 无（读 `.agents`、`.agent`） | — | `~/.gemini/config/rules/kitfold.md`（`trigger: always_on`） | 也读 `~/.gemini/GEMINI.md`，所以给 Gemini CLI 的 Profile 会到它这里 |
| Antigravity CLI（`agy`） | `~/.gemini/antigravity-cli/skills` | 同上 | Gemini CLI 的 `~/.gemini/skills`（优先级最高），`~/.gemini/config/skills` | 同上 | 不读 `~/.agents/skills` |
| Kiro（IDE、CLI） | `~/.kiro/skills`（`KIRO_HOME`） | `.kiro/skills` | 无 | `~/.kiro/steering/kitfold.md`、`.kiro/steering/kitfold.md`（`inclusion: always`） | |
| Trae / Trae CN | `~/.trae/skills` / `~/.trae-cn/skills` | 都是 `.trae/skills` | `~/.agents`，以及对方版本的全局目录 | `~/.trae/user_rules/kitfold.md` / `~/.trae-cn/user_rules/kitfold.md` | `skill-config.json` 的 `disabledSkills`（未实现写入） |
| CodeBuddy | `~/.codebuddy/skills` | `.codebuddy/skills`（WorkBuddy 也读） | IDE 还读 `~/.claude`、`~/.agents`、`~/.openclaw` | `~/.codebuddy/rules/kitfold.md`（`alwaysApply: true`） | CLI 嵌套 5 层；`skillOverrides`（未实现写入） |
| WorkBuddy | `~/.workbuddy/skills` | 未确认，不部署 | 无 | 无 | |
| 通义灵码 Lingma | `~/.lingma/skills` | `.lingma/skills` | `~/.agents`、`.agents` | 项目 `.lingma/rules/kitfold.md`（`trigger: always_on`） | 2026-05 改名 Qoder CN IDE；VS Code 插件不支持技能 |
| Qoder / Qoder CN | `~/.qoder/skills` / `~/.qoder-cn/skills` | 都是 `.qoder/skills` | `~/.agents`；Qoder CN 还读 `~/.qoder/skills`、`.lingma/skills` | `~/.qoder/AGENTS.md` / `~/.qoder-cn/AGENTS.md` | |
| Continue | `~/.continue/skills` | `.continue/skills` | 项目 `.claude/skills` | `~/.continue/rules/kitfold.md`（`alwaysApply: true`） | **跳过链接进来的技能目录**，Kitfold 没法用链接分配 |
| Grok Build | `~/.grok/skills`（`GROK_HOME`） | `.grok/skills`（向上到 git 根） | `~/.agents`、`~/.claude`、`~/.cursor` 及项目目录 | `~/.grok/rules/kitfold.md` | 还读 `~/.claude/CLAUDE.md` 和 `~/.claude/rules`；`bundled/skills` 由服务器同步；嵌套 5 层 |
| OpenClaw / AutoClaw / QClaw | `<state>/skills`、`<state>/workspace/skills` | 仅登记的项目 | `~/.agents`（默认 state 目录时） | 无 | AutoClaw、QClaw 是 OpenClaw 的发行版，state 目录分别是 `~/.openclaw-autoclaw`、`~/.qclaw` |
| Kimi Code CLI | `~/.kimi-code/skills`（`KIMI_CODE_HOME`） | `.kimi-code/skills` | `~/.agents` | `~/.kimi-code/AGENTS.md` | 旧的 Python 版 kimi-cli 已归档 |
| Qwen Code | `~/.qwen/skills`（`QWEN_HOME`） | `.qwen/skills`（只看启动目录） | `~/.agents` | `~/.qwen/rules/kitfold.md` | `skills.disabled`（未实现写入） |
| Hermes Agent | `~/.hermes/skills`（`HERMES_HOME`） | `.hermes/skills` | 项目 `.agents` | `~/.hermes/SOUL.md` 的托管块 | 项目技能要先加入信任列表 |

### 装没装

在调研的这台 Mac 上，Kiro、Trae、Devin/Windsurf、CodeBuddy、Lingma、Continue、WorkBuddy、OpenClaw、AutoClaw、QClaw 都只剩配置目录（App 和命令都不在），有的目录还是 skills CLI 链接技能时顺手建的。所以这些 Agent 设了 `configDirMeansInstalled: false`：看命令或 App（`markers`）判断是否装了；只有目录时照样列出、照样清理失效链接，但默认不管理。

### 发现与自定义

- **自动发现** `AgentDiscovery`：`~/.<名字>/skills`、`~/.config/<名字>/skills` 里至少有一个技能，又不属于任何已知 Agent、来源或 Kitfold 自己，就当作一个 Agent 列出来（"在这台 Mac 上找到"）。这个目录也可能只是一个技能合集或仓库，所以在用户打开开关之前不管理它，也不推测它的项目目录。
- **自定义** `customAgents`（kitfold.json）或设置 › Agent › 添加 Agent…。

