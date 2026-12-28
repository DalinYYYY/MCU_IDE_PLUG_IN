# 更新日志 (CHANGELOG)

## Registry `v2.1.3` (2026-12-28)

12 个官方插件分别设立独立目录，附使用说明和流程图。根索引改为指向各自目录，旧 packages/ 下载路径继续可用。安装包版本和内容均未改变。

## Registry `v2.1.2` (2026-12-28)

从当前索引和分发目录移除旧 AC5 工具链包。自研商业编译器适配器由独立的 [MCU_IDE_TOOLCHAINS](https://github.com/daliny1024-glitch/MCU_IDE_TOOLCHAINS) 仓库提供。其余 12 个插件保持原版本。

## Registry `v2.1.1` (2026-12-27)

首次发布 McuIDE 官方插件集合至 `DalinYYYY/MCU_IDE_PLUG_IN`：

- **`mcuide.toolchain-ac5` `v5.06.7`** — Arm Compiler 5 (AC5 5.06.7) 工具链插件（SHA-256: `677789b52bae5b3c159e8000a301c1d28ee206a20e7bb4d33dee43168f923858`）
- **`mcuide.daplink-studio` `v0.3.3`** — DAPLink Studio (烧录 / 多扇区 / 高速采集)（SHA-256: `2e65b3d0879b19dc467e2d499856b337270f6a52423242b65db702a81e4510a1`）
- **`mcuide.can-protocol-panel` `v2.1.1`** — CAN / FDCAN / DBC 电机协议分析仪（SHA-256: `1f1e94d81ac8d94b360a2143d836f0c5bdbf3da8ef8303375460ab33742b0145`）
- **`mcuide.rtos-inspector` `v1.0.0`** — RTOS 内核感知视图 (FreeRTOS / RT-Thread)（SHA-256: `4d346db864c3151b8c26837ea6a5405c6c284b4715c7cb44198616ffd7c7120e`）
- **`mcuide.protocol-plotter` `v1.0.0`** — 协议解包与波形桥接 (VOFA+ / JustFloat / 自定义帧)（SHA-256: `1a407c104f68b9158eccb8ab096614c7ca3448c1448c19a32ce0870766d5a516`）
- **`mcuide.motor-foc-studio` `v1.0.0`** — 电机 FOC / PID 实时调参工作台（SHA-256: `bc8cf1efb33583b2138e167d43f99c4e7e20b004f47621f54f7d360465a76bf6`）
- **`mcuide.static-analyzer` `v1.0.1`** — 嵌入式 C / MISRA-C 静态合规检查器（SHA-256: `cb5498e01522cbf0a81ae3982df2944f0a6d1ee3474ff48084177fd0997c0438`）
- **`mcuide.cubemx-sync` `v1.0.0`** — STM32CubeMX (.ioc) 引脚与时钟洞察（SHA-256: `c9e56dea1156f2a8e1e32a310351f21173e4948edefaea175328a4bfd5826e69`）
- **`mcuide.stm32g4-svd-pack` `v2.0.0`** — STM32G474 / G491 CMSIS-SVD 芯片包（SHA-256: `00eb190334b19d7d54e8270beec4b07bfa51668c4ce65468cf5c5f26b6e907d7`）
- **`mcuide.mcp-stm32-helper` `v1.0.0`** — MCP 嵌入式计算与位域助手（SHA-256: `bf97067649cf9b222105ed1dc17e5ed71773308b28a563051286297b18784e05`）
- **`mcuide.cli-ninja-toolchain` `v1.12.1`** — Ninja / Arm Compiler CLI 诊断工具包（SHA-256: `004f54d0536ed8a3e46633be2707ba054a652f2e0e9a241c315d72106ca00513`）
- **`mcuide.theme-nordic-slate` `v1.0.0`** — Nordic Slate 工业冷蓝主题（SHA-256: `fbb8de9ea1583c6a93f651a8c49aca369be79332690544eb3abb4c6d0aba33c4`）
- **`mcuide.backend-cmake-inspector` `v1.0.0`** — CMake / Makefile 进程外后端扩展（SHA-256: `df1a72cf92051f568be8a0a7c43cf83695dc663a8c9d522937b7ea750242a4f8`）
