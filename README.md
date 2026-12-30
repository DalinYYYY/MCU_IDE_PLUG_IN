# McuIDE 官方插件仓库 (`MCU_IDE_PLUG_IN`)

> **仓库索引版本** `v2.1.5` · **更新日期** `2026-12-30`
> **索引地址**：`https://raw.githubusercontent.com/DalinYYYY/MCU_IDE_PLUG_IN/main/index.json`

本仓库存放 PinGo / McuIDE 桌面端可在线拉取、校验 SHA-256 并安装的官方插件。

点击下表中的插件 ID 查看图文说明。每个 [插件目录](./plugins/) 包含 README.md、images/ 和安装包。packages/ 用于兼容旧版下载地址。

## 已发布插件清单（含版本与完整性校验）

| 插件 ID | 名称 | 版本 | 平台 | 最低 McuIDE 版本 | 体积 | SHA-256 (前 12 位) |
|---|---|---|---|---|---|---|
| [`mcuide.daplink-studio`](./plugins/mcuide.daplink-studio/README.md) | DAPLink Studio (烧录 / 多扇区 / 高速采集) | **`v0.3.4`** | `any` | `>=0.9.19` | 15.79 MiB | `cf2ec1946a60` |
| [`mcuide.arch-atlas`](./plugins/mcuide.arch-atlas/README.md) | ArchAtlas 嵌入式架构与并发透视图 | **`v0.4.2`** | `any` | `>=0.9.19` | 97.7 KiB | `b14c1915ac5b` |
| [`mcuide.can-protocol-panel`](./plugins/mcuide.can-protocol-panel/README.md) | CAN / FDCAN / DBC 电机协议分析仪 | **`v2.1.2`** | `any` | `>=0.9.19` | 7.1 KiB | `ba364df7f03b` |
| [`mcuide.rtos-inspector`](./plugins/mcuide.rtos-inspector/README.md) | RTOS 内核感知视图 (FreeRTOS / RT-Thread / Zephyr) | **`v1.1.0`** | `any` | `>=0.9.19` | 11.2 KiB | `98470b2f9ab0` |
| [`mcuide.protocol-plotter`](./plugins/mcuide.protocol-plotter/README.md) | 协议解包与波形桥接 (VOFA+ / JustFloat / 自定义帧) | **`v1.0.1`** | `any` | `>=0.9.19` | 5.4 KiB | `24e4852dfda4` |
| [`mcuide.motor-foc-studio`](./plugins/mcuide.motor-foc-studio/README.md) | 电机 FOC / PID 实时调参工作台 | **`v1.0.1`** | `any` | `>=0.9.19` | 5.7 KiB | `55c182abec09` |
| [`mcuide.static-analyzer`](./plugins/mcuide.static-analyzer/README.md) | 嵌入式 C / MISRA-C 静态合规检查器 | **`v1.0.2`** | `any` | `>=0.9.19` | 5.6 KiB | `d23ee679dc86` |
| [`mcuide.cubemx-sync`](./plugins/mcuide.cubemx-sync/README.md) | STM32CubeMX (.ioc) 引脚与时钟洞察 | **`v1.0.1`** | `any` | `>=0.9.19` | 5.0 KiB | `7941e7d0c347` |
| [`mcuide.stm32g4-svd-pack`](./plugins/mcuide.stm32g4-svd-pack/README.md) | STM32G474 / G491 CMSIS-SVD 芯片包 | **`v2.0.0`** | `any` | `>=0.9.12` | 1.7 KiB | `00eb190334b1` |
| [`mcuide.mcp-stm32-helper`](./plugins/mcuide.mcp-stm32-helper/README.md) | MCP 嵌入式计算与位域助手 | **`v1.0.0`** | `any` | `>=0.3.0` | 2.0 KiB | `bf97067649cf` |
| [`mcuide.cli-ninja-toolchain`](./plugins/mcuide.cli-ninja-toolchain/README.md) | Ninja / Arm Compiler CLI 诊断工具包 | **`v1.12.1`** | `any` | `>=0.3.0` | 0.7 KiB | `004f54d0536e` |
| [`mcuide.theme-nordic-slate`](./plugins/mcuide.theme-nordic-slate/README.md) | Nordic Slate 工业冷蓝主题 | **`v1.0.0`** | `any` | `>=0.3.0` | 0.7 KiB | `fbb8de9ea158` |
| [`mcuide.backend-cmake-inspector`](./plugins/mcuide.backend-cmake-inspector/README.md) | CMake / Makefile 进程外后端扩展 | **`v1.0.0`** | `any` | `>=0.3.0` | 1.1 KiB | `df1a72cf9205` |

## 在 McuIDE 中使用

1. 打开 McuIDE（`v0.9.6+` 默认已内置本仓库源，无需手动配置 URL）。
2. 打开左侧 **插件中心** -> **插件市场** -> 点击需要安装的插件（如 **DAPLink Studio**）一键安装。
3. **如本仓库设为私有（Private）**：在插件中心右上角 **GitHub 配置** 中填入 GitHub Personal Access Token（需具备 `Contents: Read` 权限），保存后即可自动拉取列表并下载安装；若设为公开（Public）则开箱免 Token 下载。
4. **国内加速**：可在 **GitHub 配置** 中填入 GitHub 代理镜像前缀（仅公开仓库生效）。

## 商业编译器适配器

已有 Keil 时选 AC5/AC6 连接器，已有 IAR 时选 IAR 连接器。工具链源 `daliny1024-glitch/MCU_IDE_TOOLCHAINS` 需要仓库读取权限。商业编译器需本机有效许可。
