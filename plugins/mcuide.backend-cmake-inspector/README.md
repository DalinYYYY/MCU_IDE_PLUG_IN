# CMake 与 Makefile 检查器

通过进程外 JSON-RPC 后端识别工程根目录中的构建文件。

![工程根目录 → 文件检测 → 构建文件列表](./images/guide.svg)

## 快速使用

1. 确认 py 命令可以启动 Python，打开待检查的工程根目录。
2. 调用 cmake-rpc 后端的 probe 方法，传入工程根目录 rootDir。
3. 查看 detectedBuildFiles 字段。检查器识别 CMakeLists.txt、Makefile 和 meson.build，不执行构建。

插件 ID　`mcuide.backend-cmake-inspector`
