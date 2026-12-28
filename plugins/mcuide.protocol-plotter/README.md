# 协议波形桥接

将串口或 RTT 字节流转换为可观察的波形通道。

![串口 / RTT → 协议解包 → 示波器](./images/guide.svg)

## 快速使用

1. 在 IDE 中连接串口或启动 RTT，确认数据持续到达。
2. 在插件面板选择数据源，再按发送端格式选择 JustFloat、FireWater 或自定义帧。
3. 检查通道顺序并查看波形。若数值跳变，先核对帧边界和数据类型。

插件 ID　`mcuide.protocol-plotter`
