# 更新日志 (CHANGELOG)

## Registry `v2.1.5` (2026-12-30 16:31:30 +0800)

- 架构透视图更新至 0.4.2，扩展多架构、任务和调用关系分析。
- RTOS 内核感知视图更新至 1.1.0，新增 Zephyr、堆趋势与 IPC 视图。
- CAN、协议绘图、FOC、静态分析和 CubeMX 面板适配明暗主题，部分面板更新图标。
- 基于含未提交修改的本地工作区打包。标签对应发布的制品、文档和索引。

- **`mcuide.daplink-studio` `v0.3.4`** — DAPLink Studio (烧录 / 多扇区 / 高速采集)（SHA-256: `cf2ec1946a60ad568995635b5d8ba36f1b652642e3957f957ca501c8e545b3c4`）
- **`mcuide.arch-atlas` `v0.4.2`** — ArchAtlas 嵌入式架构与并发透视图（SHA-256: `b14c1915ac5badc36157cac10f2964de44b915e98e795bf287840157f97f00f1`）
- **`mcuide.can-protocol-panel` `v2.1.2`** — CAN / FDCAN / DBC 电机协议分析仪（SHA-256: `ba364df7f03b8ef485baa4b897c7b7c8cc1b5312dcf89c661e6fba82d42a4af3`）
- **`mcuide.rtos-inspector` `v1.1.0`** — RTOS 内核感知视图 (FreeRTOS / RT-Thread / Zephyr)（SHA-256: `98470b2f9ab03d98850efc52ef3a0294c5f75b8bf4013f6ce544b1de5f0eb9aa`）
- **`mcuide.protocol-plotter` `v1.0.1`** — 协议解包与波形桥接 (VOFA+ / JustFloat / 自定义帧)（SHA-256: `24e4852dfda45665670d9e079861b7868cde7d102f4fe5902f4e00e9d77a5dd8`）
- **`mcuide.motor-foc-studio` `v1.0.1`** — 电机 FOC / PID 实时调参工作台（SHA-256: `55c182abec09c4df48c3df2470cc8fe2c55d01c3375e5c2e1f754b82ce087f76`）
- **`mcuide.static-analyzer` `v1.0.2`** — 嵌入式 C / MISRA-C 静态合规检查器（SHA-256: `d23ee679dc8602f03f8a98bd5630af3ccd25738adb790eb735912684b129ea77`）
- **`mcuide.cubemx-sync` `v1.0.1`** — STM32CubeMX (.ioc) 引脚与时钟洞察（SHA-256: `7941e7d0c34746c360d16aa1ac58ebd8c151daaf4cc153adfe26ec4c3c70eb80`）
- **`mcuide.stm32g4-svd-pack` `v2.0.0`** — STM32G474 / G491 CMSIS-SVD 芯片包（SHA-256: `00eb190334b19d7d54e8270beec4b07bfa51668c4ce65468cf5c5f26b6e907d7`）
- **`mcuide.mcp-stm32-helper` `v1.0.0`** — MCP 嵌入式计算与位域助手（SHA-256: `bf97067649cf9b222105ed1dc17e5ed71773308b28a563051286297b18784e05`）
- **`mcuide.cli-ninja-toolchain` `v1.12.1`** — Ninja / Arm Compiler CLI 诊断工具包（SHA-256: `004f54d0536ed8a3e46633be2707ba054a652f2e0e9a241c315d72106ca00513`）
- **`mcuide.theme-nordic-slate` `v1.0.0`** — Nordic Slate 工业冷蓝主题（SHA-256: `fbb8de9ea1583c6a93f651a8c49aca369be79332690544eb3abb4c6d0aba33c4`）
- **`mcuide.backend-cmake-inspector` `v1.0.0`** — CMake / Makefile 进程外后端扩展（SHA-256: `df1a72cf92051f568be8a0a7c43cf83695dc663a8c9d522937b7ea750242a4f8`）

## Registry `v2.1.4` (2026-12-28)

McuIDE 官方插件集合 `DalinYYYY/MCU_IDE_PLUG_IN`：

- **`mcuide.daplink-studio` `v0.3.4`** — DAPLink Studio (烧录 / 多扇区 / 高速采集)（SHA-256: `cf2ec1946a60ad568995635b5d8ba36f1b652642e3957f957ca501c8e545b3c4`）
- **`mcuide.arch-atlas` `v0.1.0`** — ArchAtlas 嵌入式架构与并发透视图（SHA-256: `79a40a6855c4f4a0a054f51fb25d5685d2f30916b96671ba435915c38a7da18a`）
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
