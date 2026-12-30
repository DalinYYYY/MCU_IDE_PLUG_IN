# RTOS 内核观察器

查看 FreeRTOS、RT-Thread 或 Zephyr 的任务状态、优先级、栈余量、堆趋势和 IPC 对象。

![调试符号 → 任务列表 → 栈余量](./images/guide.svg)

## 快速使用

1. 使用带调试符号的固件启动调试会话。
2. 打开 RTOS 面板，确认识别出的内核和任务名称。
3. 比较各任务的栈高水位和堆余量。列表为空时检查 ELF 是否与运行固件一致。

插件 ID　`mcuide.rtos-inspector`
