# CAN 协议分析仪

按 DBC 定义解码 CAN 报文，把信号值送到示波器。

![CAN 帧 → DBC 解码 → 物理量](./images/guide.svg)

## 快速使用

1. 打开协议面板，载入与当前设备匹配的 DBC。
2. 选择报文 ID，输入对应的数据字节，或接入串口、RTT 帧流。
3. 核对起始位、字节序和比例系数，选择需要观察的信号推送至示波器。

插件 ID　`mcuide.can-protocol-panel`
