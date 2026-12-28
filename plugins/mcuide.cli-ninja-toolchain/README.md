# Ninja 与 Arm 工具诊断

检查本机 Ninja 和 Arm Compiler 5 命令是否可用。

![工具路径 → 版本命令 → 诊断输出](./images/guide.svg)

## 快速使用

1. 先安装需要检查的工具，并确保 IDE 可以找到对应可执行文件。
2. 在已安装插件的命令区运行 ninja.version 或 armcc.version。
3. 查看版本与授权输出。命令找不到时检查工具链路径。本插件不附带编译器或授权。

插件 ID　`mcuide.cli-ninja-toolchain`
