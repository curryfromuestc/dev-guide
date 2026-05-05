# chipdev-method

> 芯片前端设计方法论库 —— 性能模型、行为模型、RTL、以及行为模型↔RTL difftest。

[English README](./README.md)

`chipdev-method` 是一个 Claude Code 插件，把一套**任务导向**的芯片前端设计方法论
固化为可显式调用的命令。它**只装知识、只显式触发** —— 不做脚手架，不跑自动化。
每个命令返回的是经过压缩的、有立场的判断、不变量、反例与最小契约。

插件的入口按**你正要做什么**组织，而不是**该读哪一章**。

---

## 为什么要做这个插件

芯片前端项目通常会产出三种产物：

- **性能模型** —— 周期精确模拟器，用于微架构探索。
- **行为模型** —— 功能正确性参考模型，用于 ISA / 数据流验证。
- **RTL** —— 最终可综合的硬件。

这三者通常由不同团队、不同方法论分别构建，**接缝处**就是集成痛点的来源 ——
接口漂移、difftest 状态对不上、可观测性事后才补、本该生成的样板代码反复手写。

`chipdev-method` 提炼了一组让三者保持一致性的横切实践：

- 单一真源接口 DSL，同时产出三种产物；
- 契约先于约定；
- 性能模型采用非阻塞 advance / idle 语义；
- 行为模型为 RTL difftest 预埋探针；
- 提交/事务驱动的采样、DUT 推 ref 的拓扑；
- audit 与 diagnose 路由到 Codex 做 adversarial review 与故障救援。

---

## 安装

### 通过 Marketplace（推荐）

```text
/plugin marketplace add curryfromuestc/dev-guide
/plugin install chipdev-method@chipdev-method
```

第一条把本仓库注册为 Claude Code 的一个 marketplace；第二条从中安装插件。

### 前置依赖

- [Claude Code](https://claude.com/claude-code) v1.x 及以上。
- 仅当使用 `audit` 与 `diagnose` 时需要：
  [`codex-plugin-cc`](https://github.com/openai/codex-plugin-cc) 已安装，
  且 `codex` 命令在 `PATH` 中。
  其他六个 skill 不依赖 Codex。

---

## Skill 一览

八个 skill，均通过 `/chipdev-method:<name>` 显式调用。**不**靠隐式关键词触发。

| 命令 | 何时使用 |
|---|---|
| `/chipdev-method:choose-artifact` | 开始新芯片 / 新模块，纠结先写性能模型、行为模型还是 RTL。 |
| `/chipdev-method:define-contracts` | 设计接口、状态契约、可观测性钩子、对齐点，或单一真源 DSL。 |
| `/chipdev-method:build-perf-model` | 实现周期精确模拟器：调度模型、流水线原语、内存抽象、idle/advance 契约。 |
| `/chipdev-method:build-behavior-model` | 构建参考行为模型：解耦时序但保留架构可见状态，为 difftest 预埋。 |
| `/chipdev-method:build-rtl` | 写 SystemVerilog —— 模块边界、可综合约束、可观测性预埋、lint 纪律。 |
| `/chipdev-method:align-and-difftest` | 搭 behavior↔RTL difftest：采样点、推/拉方向、探针、快照调试。 |
| `/chipdev-method:audit` | 让 Codex adversarial 审计当前改动是否符合方法论。 |
| `/chipdev-method:diagnose` | 让 Codex 调查 build / sim / difftest / perf 故障并定位根因。 |

完整路由表见 [`plugins/chipdev-method/INDEX.md`](./plugins/chipdev-method/INDEX.md)。

---

## 一分钟方法论

插件反复回到的六条不变量：

1. **生成优于手写。** 模块连接、接口绑定等样板代码由 DSL 自动生成；
   只手写每个模块的行为内核。
2. **契约优于约定。** 接口是带数据字段和协议注解的形式契约，不是命名约定或注释。
3. **组合优于继承。** 子系统通过组合聚合；继承只用于"自动生成基类 → 手写实现"
   这一条线。
4. **配置优于硬编码。** 运行时参数（仿真步长、空闲阈值、转储过滤）放 JSON 配置，
   不放代码里。
5. **稀疏优于预分配。** 内存与资源按首次访问分配；用稀疏表支持大地址空间。
6. **确定性优于并发。** 模块按顺序在非阻塞 advance(cycles) 契约下推进；
   避免 SC_THREAD 协程的复杂度与切换开销。

这六条贯穿所有 skill，覆盖三种产物。

---

## 来源标注

每个 skill 内的章节都会标注以下五种来源之一：

- `[abstract]` —— 跨实现的通用方法论判断。
- `[case: <项目>]` —— 来自某个公开开源项目。
- `[industry-pattern]` —— 多个公开来源印证的共性模式。
- `[inferred]` —— 推理外推、尚未与真实项目对齐。
- `[TBD]` —— 占位，待后续补充。

被引用的开源项目包括 OpenXiangShan/difftest、NEMU、Spike、lowRISC Ibex、BOOM、
gem5、SST、libsystemctlm-soc、Imperas DV / RVVI 等。

---

## License

Apache License 2.0，详见 [LICENSE](./LICENSE)。

## 贡献

分支策略：

- `master` —— 仅合入有 tag 的稳定版本。
- `dev` —— 日常开发。

Issue / PR 提到 `dev`；带 tag 的发布从 `dev` 合到 `master`。
