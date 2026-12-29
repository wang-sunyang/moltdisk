# 变更策略（Change Policy）

本文件是蜕冗 moltdisk 的**变更分级与门禁事实源**。规则冲突时按下列优先级取用：

```text
安全与合规 > 上位治理契约（维护者另行持有，不入库）
           > 本文件 > 各文档与 PR 模板 > 口头说明
```

本仓库的核心风险是**误删**：工具的输出会被用来决定删什么，因此任何影响「判定哪些目录可清理」的改动，级别都比代码行数看起来更重。

## 一、权限边界

| 对象 | 谁能动 | 说明 |
|---|---|---|
| `main` 分支 | 仅维护者（走 PR 合并） | 禁止直接 push；分支保护由维护者在仓库设置中确认 |
| `.github/workflows/**`、`.github/CODEOWNERS`、`.github/release-header.md` | 仅维护者 | 影响门禁与发布文案，按 A 类独立 PR |
| `Cargo.lock`、`rust-version`（MSRV） | 维护者确认后变更 | 影响下游构建环境，按 B/C 类并需说明 |
| `LICENSE`、`TRADEMARK.md` | 仅维护者 | 变更前必须有 ADR |
| Release、tag、crates 发布 | 仅维护者 | tag 决定发布内容，见 `docs/release-checklist.md` |
| `src/**`、`tests/**`、`docs/**` | 贡献者可改 | 通过 PR 提交，受本文件门禁约束 |

贡献者不得自行声明豁免，也不得修改门禁脚本或放宽断言让改动通过。

## 二、改动分级

对外可观察行为包括：CLI 子命令与参数、输出字段与表格布局、判定某目录「可清理」的规则与默认开关、退出码、MSRV、发布产物名与平台矩阵。

| 级别 | 判定 | 必须做的事 |
|---|---|---|
| A 治理类 | 只动 `docs/**`、`.github/**`、`scripts/**`、`README.md`、`README.zh-CN.md`、`CONTRIBUTING.md`、`GOVERNANCE.md`、`AGENTS.md`、`AUTHORS.md`、`.mailmap`、`LICENSE`、`TRADEMARK.md` | 不需改版本；需通过文档门禁（见第四节） |
> `scripts/**` 指治理脚本（变更门禁、大小提醒、生成物校验等），归 A 治理类。产品代码或构建产物不得放入 `scripts/` 规避分类；放入即视为分类错误，由评审驳回。

| B 内部改动 | 动 `src/**`、`tests/**`，但不改变对外可观察行为 | `cargo test` + `clippy` + `fmt` 必须通过；PR 描述写清「为什么不是行为变更」；声明 `no-changeset` 须维护者写入确认行 |
| C 功能改动 | 新增规则、新增子命令/参数、改变输出字段或默认开关 | 必须更新 `CHANGELOG.md` 与 `Cargo.toml` 的 `version`，按 SemVer 递增 |
| D 破坏性改动 | 改变既有参数语义或输出格式（破坏脚本解析）、改变退出码含义、把 `default: false` 的规则改为默认开启、提高 MSRV、改变发布产物命名 | 必须先写 ADR，独立 PR，附迁移说明与回滚方式 |

判不准是否属于 D 时，按 D 处理并停下来请求维护者确认。

### 二之一、版本契约

- 版本号遵循 SemVer，写在 `Cargo.toml` 的 `version`，与 `CHANGELOG.md` 的最新条目标题一致。
- `CHANGELOG.md` 是发布说明的唯一来源：发布工作流读取它生成 Release 正文，不另写一份发布说明。
- 发布通过 `v*` tag 触发；tag 名必须与 `Cargo.toml` 的 `version` 一致（`0.1.0` → `v0.1.0`）。
- MSRV 由 `rust-version` 固定（当前 1.80），由 CI 的 `msrv` job 校验；提高 MSRV 属于 D 类。
- 版本号只能前进，已发布 tag 不得移动或复用。

## 三、PR 拆分

| 情形 | 要求 |
|---|---|
| 同时含 C 与 D | 拆成两个 PR，D 先合 |
| 同时新增规则表条目与修改扫描/输出逻辑 | 拆分：规则表与默认开关单独评审 |
| 同时含 A 与 B/C | 建议拆分；合并提交时 PR 描述必须分段说明范围 |
| 仅文档与 CHANGELOG 同步 | 可单 PR |

软阈值（仅提醒，不硬阻断）：有效变更行数 400、有效文件数 10。统计排除 `assets/**`、`docs/assets/**`、`Cargo.lock`、生成物与二进制。D 类不适用软阈值，一律独立 PR。

## 四、门禁清单

| 门禁 | 实现 | 阻断 | 适用 |
|---|---|---|---|
| 格式 | `cargo fmt --all -- --check`（CI job：`test / ubuntu-latest`） | 是 | 全部 PR |
| 静态检查 | `cargo clippy --all-targets -- -D warnings` | 是 | 全部 PR |
| 测试 | `cargo test --all`（含 `tests/cli.rs` 端到端） | 是 | 全部 PR |
| 发布构建 | `cargo build --release` | 是 | 全部 PR |
| MSRV | `cargo check --all-targets` on 1.80.0（CI job：`msrv`） | 是 | 全部 PR |
| 提交身份 | `.github/workflows/author-check.yml`（check 名 `verify commit identity`） | 是 | 全部 PR |
| 变更策略门禁 | `.github/workflows/change-policy.yml`（`scripts/check-changeset.sh`、`scripts/pr-size-check.sh`） | 是 | 全部 PR |

CI 是门禁的**实现**，不是规则来源；门禁内容以本表为准。CI 变绿不等于门禁生效，required check 与分支保护由维护者在仓库设置中确认。

## 五、误删防护的额外要求

任何触及「路径判定」的改动，除常规门禁外还必须满足：

- 规则必须有 **marker**（`Marker::Any` / `Marker::Files` / `Marker::Suffix`）：无法证明目录属于某类项目的，不得标记为可清理。
- 名字有歧义的目录（`dist`、`build`、`bin`、`venv` 等）必须 `default: false`，默认不纳入。
- 测试必须包含 **decoy 对照**：同名但无 marker 的目录必须存活。缺 decoy 断言的 PR 不予合并。
- 删除路径的任何改动都属于 D 类，必须 ADR。

## 六、回滚例外

- **已发布 tag 不移动、不复用**：发布后再发现问题的，回滚 = 发一个新的 patch 版本，并用 `cargo yank` 处理已上传的包（如已发布）。
- `Cargo.lock` 变动导致的构建差异，不允许通过「回滚 lock 文件」掩盖问题，必须定位依赖来源。
- 数据侧无回滚概念：本工具不持有用户数据，误删无法恢复，因此误删防护只能靠「先评审、后默认关闭」，不靠事后回滚。
- 回滚方案必须在 `docs/release-checklist.md` 的发布清单逐项填写。

## 七、禁止项

- 为了让门禁通过而放宽 `clippy` 级别、加 `#[allow(...)]` 掩盖真实告警、跳过或删除失败用例。
- 删除或弱化 decoy 断言、把 `Marker` 校验改成路径存在性判断。
- 移动已发布 tag、复用版本号、跳过 `CHANGELOG.md` 直接发版。
- 在源码、文档、提交信息中写入凭据、内网地址、个人可定位信息。
- CI 失败后连续重跑同一门禁超过两次仍不通过却不定位原因。

## 八、失败处理

门禁失败先修，不得绕过。判为环境抖动（rust-cache 命中异常、runner 资源不足）时可重跑一次；同一 PR 重跑同一门禁超过两次仍未通过，必须停下来定位原因并在 PR 中说明。
