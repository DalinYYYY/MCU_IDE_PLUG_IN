# McuIDE 官方插件仓库 (`MCU_IDE_PLUG_IN`)

> **仓库索引版本**：`v2.1.0` · **更新日期**：`2026-12-26`  
> **索引地址**：`https://raw.githubusercontent.com/DalinYYYY/MCU_IDE_PLUG_IN/main/index.json`

本仓库存放 McuIDE 桌面端（`>= v0.9.6`）可直接在线拉取、校验 SHA-256 并一键安装的官方插件与便携工具链包。

## 已发布插件清单（含版本与完整性校验）

| 插件 ID | 名称 | 版本 | 平台 | 最低 McuIDE 版本 | 体积 | SHA-256 (前 12 位) |
|---|---|---|---|---|---|---|
| `mcuide.toolchain-ac5` | Arm Compiler 5 (AC5 5.06.7) 工具链插件 | **`v5.06.7`** | `win32-x64` | `>=0.9.5` | 83.31 MiB (5 分卷) | `677789b52bae` |
| `mcuide.daplink-studio` | DAPLink Studio (烧录 / 多扇区 / 高速采集) | **`v0.3.3`** | `any` | `>=0.9.19` | 15.78 MiB | `2e65b3d0879b` |
| `mcuide.can-protocol-panel` | CAN / FDCAN / DBC 电机协议分析仪 | **`v2.1.0`** | `any` | `>=0.9.19` | 6.5 KiB | `d5ed719a00f2` |
| `mcuide.rtos-inspector` | RTOS 内核感知视图 (FreeRTOS / RT-Thread) | **`v1.0.0`** | `any` | `>=0.9.19` | 5.0 KiB | `4d346db864c3` |
| `mcuide.protocol-plotter` | 协议解包与波形桥接 (VOFA+ / JustFloat / 自定义帧) | **`v1.0.0`** | `any` | `>=0.9.19` | 5.0 KiB | `1a407c104f68` |
| `mcuide.motor-foc-studio` | 电机 FOC / PID 实时调参工作台 | **`v1.0.0`** | `any` | `>=0.9.19` | 5.3 KiB | `bc8cf1efb335` |
| `mcuide.static-analyzer` | 嵌入式 C / MISRA-C 静态合规检查器 | **`v1.0.0`** | `any` | `>=0.9.19` | 5.0 KiB | `80d58a14d19a` |
| `mcuide.cubemx-sync` | STM32CubeMX (.ioc) 引脚与时钟洞察 | **`v1.0.0`** | `any` | `>=0.9.19` | 4.6 KiB | `c9e56dea1156` |
| `mcuide.stm32g4-svd-pack` | STM32G474 / G491 CMSIS-SVD 芯片包 | **`v2.0.0`** | `any` | `>=0.9.12` | 1.7 KiB | `00eb190334b1` |
| `mcuide.mcp-stm32-helper` | MCP 嵌入式计算与位域助手 | **`v1.0.0`** | `any` | `>=0.3.0` | 2.0 KiB | `bf97067649cf` |
| `mcuide.cli-ninja-toolchain` | Ninja / Arm Compiler CLI 诊断工具包 | **`v1.12.1`** | `any` | `>=0.3.0` | 0.7 KiB | `004f54d0536e` |
| `mcuide.theme-nordic-slate` | Nordic Slate 工业冷蓝主题 | **`v1.0.0`** | `any` | `>=0.3.0` | 0.7 KiB | `fbb8de9ea158` |
| `mcuide.backend-cmake-inspector` | CMake / Makefile 进程外后端扩展 | **`v1.0.0`** | `any` | `>=0.3.0` | 1.1 KiB | `df1a72cf9205` |

## 在 McuIDE 中使用

1. 打开 McuIDE（`v0.9.6+` 默认已内置本仓库源，无需手动配置 URL）。
2. 打开左侧 **插件中心** -> **插件市场** -> 点击需要安装的插件（如 **Arm Compiler 5 (AC5 5.06u7)** 或 **DAPLink Studio**）一键安装。
3. **如本仓库设为私有（Private）**：在插件中心右上角 **GitHub 配置** 中填入 GitHub Personal Access Token（需具备 `Contents: Read` 权限），保存后即可自动拉取列表并下载安装；若设为公开（Public）则开箱免 Token 下载。
4. **国内加速**：可在 **GitHub 配置** 中填入 GitHub 代理镜像前缀（仅公开仓库生效）。

## Arm Compiler 5 (AC5) 插件跨电脑说明

- `mcuide.toolchain-ac5` **`v5.06.7`** 包含完整的 `armcc` / `armasm` / `armlink` / `fromelf` / `armar`、标准头文件、`armlib` & `cpplib` 以及 Arm 标准产品映射文件（`.elmap`），**不含任何个人授权文件（`TOOLS.INI`）**。
- **安装即用**：
  - 若目标电脑已安装 Keil MDK 5.37+（官方已移除 AC5），McuIDE 自动关联本机 `TOOLS.INI` 授权，直接以完整版权限编译。
  - 若目标电脑配置了企业 FlexNet 环境变量 `ARMLMD_LICENSE_FILE`，自动走对应授权。
  - 若目标电脑未安装 Keil，McuIDE 自动以 Arm 官方免费 `MDK-Lite` 模式运行，或可一键切换至内置 **Arm GNU GCC** 模式。
