# CubeMX 工程检查

从 STM32CubeMX 的 .ioc 文件中读取芯片、时钟、外设和引脚配置。

![工程 .ioc → 时钟与外设 → 引脚分配](./images/guide.svg)

## 快速使用

1. 打开含 .ioc 文件的 STM32 工程，再打开 CubeMX 检查面板。
2. 核对目标芯片型号与 SYSCLK、HCLK 和 APB 频率。
3. 在外设与引脚表中查找对应引脚，和板级连线对照。配置变更后重新读取文件。

插件 ID　`mcuide.cubemx-sync`
