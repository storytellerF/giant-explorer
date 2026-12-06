# 插件开发

插件的用途和导入方法见[主应用说明](../README.md#插件)。编译环境见[开发指南](../DEVELOPMENT.md#本地构建与验证)。

## 原生 GEP

GEP 元数据位于 `META-INF/giant-explorer-plugin.ini`：前三行依次为入口类、
Fragment 类列表（shell 插件可为空）和版本号。可选第四行 `type=shell` 表示
实现 `GiantExplorerShellPlugin` 的插件；省略或填写 `type=fragment` 则使用 Fragment 入口。
Shell 插件由宿主通过 GEP ClassLoader 实例化，注入插件管理器，并将 `group()` 返回的
操作添加到文件菜单；点击后调用 `start()`。Li 使用此方式，无需编译进宿主。

Yue 的 Fragment GEP 及资源打包见 [Yue 开发说明](yue/README.MD#fragment-gep-打包)。

## Yue HTML 打包

在仓库根目录运行 `bash plugins/yue-html/dispatch.sh --package-only`，需要 `zip`。产物 `build/yue-html/yue-html.zip` 的根目录包含 `config`、`index.html` 和 `imgTouchCanvas.js`。省略 `--package-only` 时，脚本会尝试将插件分发到已连接且安装了主应用 Debug 版的设备。

## HTML 桥接与预览

HTML 插件的 `file.fullPath()` 返回解析后的完整 URI，供 `plugin.base64(...)` 读取。保留 URI 的 scheme 和 authority，不要仅传递路径部分。

HTML 插件在 WebView 渲染进程退出时关闭预览，取消未完成的桥接调用，并销毁 WebView 与仍归 Android 所有的消息端口；已转交给 JavaScript 的端口不再重复传输或关闭。设备回归测试通过 `chrome://crash` 验证宿主应用仍能运行。该客户端实例局部抑制 `MissingOnRenderProcessGone`，用于处理 WebKit 1.17.1 对 Kotlin 父类构造调用的误报。确认所用的稳定版包含 [b/548989591 修复](https://android.googlesource.com/platform/frameworks/support/+/8003b908c7bfaecd6636512ad5cb1720a142ad51%5E%21/) 后移除。

## Content Provider 文件访问

共享 `FileSystemProvider` 通过应用 `Context.classLoader` 显式加载 `FileInstanceFactory`，以支持没有应用上下文类加载器的 Binder 调用线程。保留与文件系统库相同的路径规范化；复制文件描述符后关闭原输入流。设备回归测试覆盖这项类加载边界。
