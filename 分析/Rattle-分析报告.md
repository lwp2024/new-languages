# Rattle 分析报告

> 调研日期：2026-12-19　调研人：Qoder（基于官方仓库、README、GitHub Issues、HN 讨论与第三方资料）

## 结论先说

**Rattle 是 Anthropic 在 2026-12-17 悄悄开源的“可验证编程语言”研究预览**，现在只能拿来学习/尝鲜，不能用来做真实项目；生态基本为零，而且当前这台 Windows 机器跑不起来。

## 它是什么

- Anthropic 在 GitHub 开源的 `anthropics/rattle`（Apache 2.0），单个 "Initial release" 提交，无预告、无发布博客。
- 三门东西打包在一起：**Rattle** 语言本身（类 Rust 语法 + 依赖类型）、**AnTT**（证明助手，类似 Lean/Agda）、**x86 模型**（形式化的 x86 处理器和 Linux 进程模型）。
- 核心理念：函数写 `requires`/`ensures` 契约，编译器要求数学证明，而且证明一路覆盖到“编译出来的 x86 机器码”——不只是源码正确。目标是“以后代码大多由 AI 写时，用证明代替人工审查”。
- 演示很唬人（但都是 Anthropic 自报、未经第三方复现）：验证版 zlib 比 libdeflate 快约 1.5 倍、光线追踪器、验证编译器、Linux 能在 x86 模型上启动、23 万个 Mathlib 定理迁入 AnTT 等。
- 仓库自带两份 Agent Skills（`skills/rattle`、`skills/antt`），整个语言是**面向 AI 写代码设计的**。

## 现在能不能用？——能摸，不能用

官方自己写得很直白：
- **"Research preview. Not maintained and not accepting contributions."**（研究预览，不维护、不收贡献）
- **未做安全审计，AnTT 和 Rattle 都有已知漏洞，明确说不要用于生产环境。**
- 只有**单个提交、0 个 release、无预编译包**，必须自己从源码构建。

构建门槛（官方 README）：

| 项目 | 官方要求 | 当时本机 |
|---|---|---|
| 系统 | **仅 x86-64 Linux**（无 glibc，需 AVX2） | Windows，不支持；仓库在 Windows 上甚至 checkout 不了（文件名 `con.rs`/`Con.antt` 是 Windows 保留名，已有 issue #42） |
| 构建内存 | **32 GiB** | 16 GiB，不够 |
| 构建耗时 | **4–6 小时** bootstrap；之后改代码重编约 45 分钟 | WSL2 有但只有 docker-desktop 发行版 |
| 磁盘 | 约 10 GB（跑测试要 100 GB） | 够 |

所以本机最快的体验方式只有“读文档 + 看示例”，真要跑得借一台 32G 内存的 Linux 机器或云主机。

## 生态怎么样？——几乎没有

- **无包管理器、无 crates 注册表**：不能在别的项目里 `cargo add`；只能 Bazel monorepo 方式用。有人开 issue 问能不能用 tokio/axum，答案是没有。
- **标准库残缺**：没有 proc macro、build script、`asm!`、`repr(C)` enum，系统调用只实现了部分（连 `mmap`/`io_uring` 都没有），大部分库只有内存安全证明、没有功能契约。
- **只支持 x86-64 Linux**，macOS/Windows 都有人提 issue 要求支持。
- **FFI 只能调 C，且不验证**；作者在 HN 亲口说增量迁移/混用 Rattle crate “还想探索”。
- **社区刚起步**：开源 2 天约 1.1 万 star、597 fork（2026-12-19 数据；2026-12-30 已涨到 3.4 万+），但 issue 区已被灌水/玩梗占满，有效讨论不多；出现了一些非官方资料站（verifiedlang.com、在建的 rattle.wiki）。
- **已有批评**：发布第二天有人指出验证过的 parser 有 3 个“规格写错导致误拒合法程序”的 bug（不涉及证明检查器本身）；HN 上主要质疑是“没有路线图/治理、维护承诺不明、性能数字未独立验证”。

## 值得注意的信号

- 作者在 HN 说团队“非常投入”，“希望很快有更多分享”，说明这是个还在推进的项目，不像要弃坑。
- 官方口径有矛盾：README 说不维护，作者说团队很投入。

## 建议

1. **现在别投入**：真实项目继续用 Rust/现有技术栈；Rattle 只当技术观察。
2. **想零成本了解**：读 `rattle/docs/GUIDE.md` 和 `tests/first_programs/` 下 20 多个入门示例，结合 verifiedlang.com 的教程。
3. **想真上手试**：找一台 ≥32G 内存的 x86-64 Linux 机器（或按量付费云主机），按 `rattle/README.md` 跑 `./bootstrap.sh`，预计 4–6 小时出编译器。

## 不确定项

- 性能数字（zlib 1.5x 等）均为 Anthropic 自报，尚无外部复现。
- “是否会被长期维护”说法不一致（README 说不维护，作者说团队很投入）。

## 来源

- [anthropics/rattle 仓库主 README](https://github.com/anthropics/rattle)（官方一手）
- [rattle/README.md 与 docs/GUIDE.md](https://github.com/anthropics/rattle/blob/main/rattle/README.md)
- [verifiedlang.com — Rattle 非官方教程/速查](https://verifiedlang.com/)
- [GitHub API 仓库数据](https://api.github.com/repos/anthropics/rattle)
- [GitHub Issues #42 #48 #53 #56 等](https://github.com/anthropics/rattle/issues)
- [HackerNoon: Rattle vs. Rust](https://hackernoon.com/rattle-vs-rust-anthropics-new-programming-language-proves-code-correct-down-to-the-x86-bytes)
- [explainx.ai: Anthropic Rattle 解析](https://explainx.ai/blog/anthropic-rattle-verified-rust-like-language-antt-proof-checker-x86-model-research-preview-december-2026)
- [Hacker News 讨论（含作者回复）](https://news.ycombinator.com/item?id=50953345)
- [modulovalue: Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/)

## 本地源码快照

`source/rattle/`（2026-12-30 浅克隆，main 分支，已去 .git）
