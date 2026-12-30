# Blood 分析报告

> 调研日期：2026-12-30　调研人：Qoder（基于官方仓库 README、官网 blood-lang.org、公开报道）

## 基本信息

- **仓库**：https://github.com/anomalyco/blood （官方，别与同名研究项目 jkindrix/blood 混淆）
- **官网**：https://blood-lang.org/
- **出品方**：Anomaly（OpenCode 背后的团队）
- **开源时间**：2026-12-22
- **协议**：MIT
- **热度**：开源一周内 star 约 2.5 万（2026-12-30 通过 GitHub API 查询），issue 约 3.7k，PR 326（仅协作者可提）
- **状态**：Early pre-alpha，1.0 之前不保证向后兼容；ownership checker 有已知漏洞；加密和 TLS 未审计；官方明确说不要用于生产

## 它是什么

一句话：目标是 "A stupidly fast language for building anything" 的系统编程语言，可编译为**原生机器码和 WebAssembly**。卖点不是单一特性，而是把多个别家语言的老大难攒在一起：

- **无 GC 的内存安全，且不用写生命周期标注**。用 `view` 类型表达借用，编译器自行推断借用不能比原值活得久，报错直白（`cannot mutate or move name while view best borrows it`）。
- **Typed effects（`needs` / `provide`）**。函数声明需要哪些服务（文件系统、时钟等），编译期解析调用；测试用 `provide` 换成内存/模拟实现，不需要 mock 框架。
- **内置验证**：属性测试（随机输入，失败后自动缩小到最小复现）和模型检查（穷举有限模型所有可达状态，不变量被破坏时给出最短路径）。
- **增量编译**：官方称在自身上 360 万行代码里改一个编译器函数，`blood check` 约 0.2 秒；`blood test` 跳过结果不可能变化的测试。
- **结构化并发**：`scope` 内 `fork`，支持 `all` / `race` / `race_ok`，作用域返回前必须等所有任务收尾（含取消后的清理）。
- **`@derive` 编译期代码生成**：一个 struct 加注解自动生成 JSON / CLI / HTTP / SoA 序列化代码。
- **自带库，含原生 UI**（pkg/ui，同一份代码跑 macOS / Linux / 浏览器），还有 SQL、HTTP。
- **Refinement types**：`type Month = u8 where self >= 1 && self <= 12`，字面量越界编译不过。

## 性能数据（官方自报，未经第三方独立验证）

- 正则搜 50MB 日志比 ripgrep 14 快 2.37×
- 筛选 15MB JSON 比 jq 快 15×
- 解析浮点比 fast_float 快 1.40×
- 解码 4K JPEG 比 libjpeg-turbo 快 1.23×
- 编出的 wasm 比 Rust 版小 25%~27%（gzip 后）

基准仓库：https://github.com/anomalyco/blood-benchmarks

## 值得注意的点

- 编译器 100% 用 Blood 自己写，已自举，整个仓库约 360 万行——在语言诞生之初非常罕见。
- 项目大量借助 AI 编程工具开发（仓库含 `CLAUDE.md`、`AGENTS.md`、`skills/blood`，README 直接给出让 coding agent 装环境的 prompt）。
- 平台支持：macOS 15+ (Apple Silicon)、Linux x86-64 / arm64 是一等公民；**Windows 10/11 为实验性支持**（见 docs/windows-bootstrap.md）。

## 结论

技术上把 Rust 的生命周期痛点、Zig 的编译期元编程、Koka 的 effect 系统、TLA+ 的模型检查揉进了一门语言，设计激进。但新语言最大问题是生态与持久性，360 万行且大量 AI 生成，长期维护与质量体系仍需观察，pre-alpha 阶段语法随时可能大改。

**建议：当“技术现象”关注，别当生产工具。**

## 来源

- https://github.com/anomalyco/blood
- https://blood-lang.org/
- https://www.oschina.net/news/504503/blood-lang
- https://blog.gitcode.com/7e3c4288c98467b243bdbb6ef1b9a7b8.html

## 本地源码快照

`source/blood/`（2026-12-30 浅克隆，dev 分支，已去 .git）
