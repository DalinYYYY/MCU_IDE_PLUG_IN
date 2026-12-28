# STM32 MCP 计算助手

通过本地 MCP 服务计算 PWM 分频参数，或展开 32 位寄存器位掩码。

![输入参数 → MCP 工具 → 计算结果](./images/guide.svg)

## 快速使用

1. 确认系统可用 py 启动 Python，在插件中心的 MCP 页启动该插件服务。
2. 选择 calc_pwm_timer 或 decode_bitmask，查看工具所需的输入字段。
3. 输入定时器参数或寄存器值，调用工具并核对返回结果。计算过程无需连接开发板。

插件 ID　`mcuide.mcp-stm32-helper`
