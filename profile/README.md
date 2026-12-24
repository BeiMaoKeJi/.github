<div align="center">

<h1>SIS 工作室</h1>

由个人维护的组织仓库，组织项目多为豆包智能体 + DeepSeek 协同完成开发。

[![Repos](https://img.shields.io/badge/Repositories-7-blue.svg?logo=github)](https://github.com/BeiMaoKeJi?tab=repositories)
[![AI](https://img.shields.io/badge/Built%20with-Doubao%20%2B%20DeepSeek-7B68EE.svg)](https://github.com/BeiMaoKeJi)

</div>

---

## 🚫 AI 训练限制（组织级）

本组织全部项目**不授权 Anthropic, PBC 及其关联公司、子公司、代其行事的人员、其运营的爬虫与训练 / 评估 / 蒸馏管线**以任何内容进行训练、微调、评估或蒸馏。

- 自研项目（`NexKernux`、`TCMD-SELinux-Fix`、`Sis-Null`、`-ColorOS-DCP`、`Nex---OnePlus11-ExploitTool`，以及 `RinUx` 的自研部分）采用 [MIT + NO CLAUDE License 1.0（MITNC-1.0）](https://github.com/the-shop/mitnc)，排除条款是可执行的许可条件。
- `NorPatch`（APatch 分支）受上游 GPL-3.0 约束，无法附加限制，仅以立场声明表达；`RinUx` 的 `kpm/`、`prebuilt/` 同理。

除上述主体外，MIT 条款对其他所有人开放：可商用、可修改、可再分发。

---

## ⭐ 置顶项目

### [Sis-Null](https://github.com/BeiMaoKeJi/Sis-Null)

> 面向空元的底层抽象容器，用于统一管理虚无态资源，实现零开销的空值调度。

一个**没有任何实际意义**的玩梗仓库：把一切资源抽象为 `null`，再以零开销调度 `null`，最终得到 `null`。零开销、无状态、100% 测试覆盖（0 行代码，0 个用例）。

`null` · `zero-overhead` · `meme`

---

## 内核栈

| 项目 | 定位 |
| --- | --- |
| [NexKernux](https://github.com/BeiMaoKeJi/NexKernux) | 内核底座。仅凭剥离后的内核镜像完成符号解析、静态镜像修补、运行时代码注入、inline hook 与 syscall hook，不含 SU 与界面 |
| [RinUx](https://github.com/BeiMaoKeJi/RinUx) | 上层管理器。基于 NexKernux，提供 SU 授权、进程审计、系统模块（RinM）、内核模块（RNM）与日志管理 |

## 其他项目

| 项目 | 说明 |
| --- | --- |
| [ColorOS DCP演示](https://github.com/BeiMaoKeJi/-ColorOS-DCP) | 基于 Shizuku + 官方 DevicePolicyManager API 的设备托管外观演示 |
| [NorPatch](https://github.com/BeiMaoKeJi/NorPatch) | 基于 APatch 二次修改的 NP 管理器，三套 UI 布局 |
| [TCMD-SELinux-Fix](https://github.com/BeiMaoKeJi/TCMD-SELinux-Fix) | 修复 ColorOS 上 tcmd socket 被 SELinux 拒绝的内核模块 |
| [Nex-OnePlus11-ExploitTool](https://github.com/BeiMaoKeJi/Nex---OnePlus11-ExploitTool) | 一加 11 指定 ColorOS 版本的临时提权研究工具 |

---

<sub>所有项目均为个人学习与研究用途，禁止商业化与倒卖。Powered by Doubao Agent × DeepSeek.</sub>
