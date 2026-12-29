<!-- 标题建议：<动词> <对象>，例如「为 .cargo-cache 增加 marker 校验」。 -->

## 变更分类

- [ ] A 治理类（只动 docs/、.github/、根目录治理文件）
- [ ] B 内部改动（动代码但不改变对外可观察行为）
- [ ] C 功能改动（新增规则/参数，或改变输出）
- [ ] D 破坏性改动（参数语义、输出格式、退出码、默认开关、MSRV、产物命名）

分类口径见 `docs/engineering/change-policy.md` 第二节。判不准是否属于 D 时按 D 处理。

## no-changeset 理由（仅 B 类填写）

- 为什么这不是行为变更：
- 受影响的模块（行为不变）：

维护者确认行（**必须由维护者本人填写，提交者自填无效**）：

```text
no-changeset-approved-by: <维护者姓名或评论链接>
```

## 版本影响

- [ ] 不改版本（A / B 类）
- [ ] `Cargo.toml` 的 `version` 递增：`<旧>` → `<新>`
- [ ] `CHANGELOG.md` 已更新
- [ ] tag 计划：`v<新版本>`（发版时由维护者打）

## 变更内容

做了什么，为什么。涉及取舍时写清放弃了什么。

## 规则表改动（如涉及）

- [ ] 新规则落在 `src/kinds.rs` 的 `RULES` 表
- [ ] marker 类型：`Any` / `Files` / `Suffix`，选择理由：
- [ ] 名字是否有歧义（`dist`/`build`/`bin`/`venv` 等）：是 → `default: false`
- [ ] 正例断言：命中场景
- [ ] decoy 断言：同名无 marker 目录存活

## 拆分说明

- 是否触及多个互不相关的功能：
- 是否需要拆 PR：
- 含 D 类改动时，说明为何必须独立：

## 验收

| 需求/缺陷 | 验证方式 | 结果 |
|---|---|---|
| | 单元测试 / 端到端 / 三平台 CI / 人工抽样 | |

## CI 清单

- [ ] `cargo fmt --all -- --check`
- [ ] `cargo clippy --all-targets -- -D warnings`
- [ ] `cargo test --all`（含 `tests/cli.rs`）
- [ ] `cargo build --release`
- [ ] `msrv`（1.80.0）通过
- [ ] 三平台 matrix 全绿（ubuntu / macos / windows）
- [ ] 提交身份通过（`verify commit identity`）
- [ ] 变更策略门禁通过（`change policy gate`）

## 风险与回滚

- 误报风险：本次判定是否可能命中用户手写目录，靠什么排除：
- 回滚方式：发新 patch 版本；数据侧不可回滚，因此误删防护只能靠评审与默认关闭

## 自查

- [ ] 未修改白名单外或无关文件
- [ ] 未写入凭据、内网地址、个人可定位信息
- [ ] 未放宽 clippy、未加 `#[allow]` 掩盖真实告警、未删除 decoy 断言
