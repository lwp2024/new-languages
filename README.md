# 新语言

两门 2026 年 12 月出现的新编程语言的资料合集：**Blood** 和 **Rattle**。

| | Blood | Rattle |
|---|---|---|
| 出品方 | Anomaly（OpenCode 背后的团队） | Anthropic |
| 开源时间 | 2026-12-22 | 2026-12-17 |
| 仓库 | [anomalyco/blood](https://github.com/anomalyco/blood) | [anthropics/rattle](https://github.com/anthropics/rattle) |
| 官网 | [blood-lang.org](https://blood-lang.org/) | [verifiedlang.com](https://verifiedlang.com/)（非官方） |
| 协议 | MIT | Apache 2.0 |
| 定位 | 通用系统编程语言，编译到原生 + WebAssembly | 可验证编程语言（形式化验证）研究预览 |
| 核心卖点 | 无 GC 且免生命周期标注的内存安全、`needs`/`provide` 副作用、属性测试 + 模型检查、增量编译、`@derive` 元编程、原生 UI 库 | `requires`/`ensures` 契约 + 数学证明，验证一直覆盖到编译出的 x86 机器码；附带 AnTT 证明助手和 x86 模型 |
| 现在能用吗 | 能装能跑（Windows 仅实验性支持），early pre-alpha，不能上生产 | 不能：仅 x86-64 Linux，需 32 GiB 内存、4–6 小时从源码构建，无 release；本机 Windows 跑不起来 |
| 生态 | 刚起步，内置若干库（UI/SQL/HTTP/verify） | 基本为零，无包管理器、标准库残缺、只支持 x86-64 Linux |
| 结论 | 当技术现象关注，别当生产工具 | 只能学习/尝鲜，别投入 |

## 目录结构

```
.
├── README.md
├── 分析/
│   ├── Blood-分析报告.md
│   └── Rattle-分析报告.md
└── source/
    ├── blood/     # anomalyco/blood 源码快照（浅克隆，dev 分支）
    └── rattle/    # anthropics/rattle 源码快照（浅克隆，main 分支）
```

## 说明

- `source/` 下为 2026-12-30 浅克隆（`--depth 1`）的官方源码快照，已去掉各自 `.git` 历史，仅作资料留存；版权与许可证归各自项目所有（Blood: MIT，Rattle: Apache 2.0，原始 LICENSE 文件保留在各自目录内）。
- Rattle 源码中有 4 个文件因文件名是 Windows 保留名/含非法字符（`con.rs`、`Con.antt`、两个 `pushout_iso*.antt`），在 Windows 上检出时被改名为 `_con.rs`、`_Con.antt`、`pushout_iso_star.antt`，内容与原文件一致。
- 两门语言都明确声明**不能用于生产环境**（pre-alpha / research preview，未审计）。分析报告里的性能数据均为各自官方自报，未经第三方独立验证。
- 分析报告基于 2026-12-19 与 2026-12-30 的调研，仓库 star 等数字会随时间变化。
