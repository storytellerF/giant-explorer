# 界面规范与目录导航

## 主题、图标与界面组件

Li 和 Yue 独立应用使用 Material 3 浅色/深色主题、可滚动的介绍与使用指引页，并由 Activity 统一避让系统栏。Li 的压缩操作由 Giant 宿主提供，独立页展示操作指引；Yue 首页使用系统文件选择器打开图片。Yue 预览底部提示单独占据布局空间，不覆盖图片。

Giant、Li、Yue 的启动图标使用矢量 adaptive icon，并提供单色图层；minSdk 26 下不再维护旧位图启动图标。Giant 和 Li 的 Debug 通知通过资源覆盖使用透明底单色图标，不改变 LeakCanary 的诊断行为。插件操作菜单读取已安装应用的图标；导入插件按入口类识别 Li/Yue，HTML 和未知插件使用类型图标，重命名插件包不会影响识别。

主应用 EasyLauncher 任务显式跟踪 `src/main/res/**/ic_launcher*.xml`，图标变更会重新生成 Debug 标记；不要直接修改 `build/generated/res/easylauncherDebug` 中的产物。

Debug 通知覆盖保留与 LeakCanary 2.14 相同的 `drawable-anydpi-v21` 限定符，避免系统优先选中依赖资源；对应 `lint.xml` 仅对该目录豁免 `ObsoleteSdkInt`。`keep_notification_icon.xml` 保留由依赖字节码引用的通知资源。升级 LeakCanary 时核对资源名称与限定符。

- `app/src/main/res/values/design_styles.xml` 定义共享文字、按钮、表单、工具栏与弹窗样式，浅色和深色主题共用 Material 语义颜色。菜单和浮层共用这些样式。内容弹窗继承 `GiantDialogFragment`，统一圆角、最大宽度和键盘缩放；长表单使用滚动容器。路径选择的正文可滚动，操作区固定在底部；避免固定窗口高度遮挡软键盘上方的按钮。排序面板固定标题与完成按钮，只滚动选项区。文件菜单按传输、信息、删除分组，删除使用错误色。
- 页面外边距使用 `screen_padding`，宽屏通过 `values-w600dp` 增大边距。交互控件至少保留 48dp 的触摸区域，长内容放入可滚动容器。
- 原生界面沿用 ViewBinding；后台任务中的 Compose 行通过 `GiantComposeTheme` 读取宿主颜色。界面样式不单独维护业务状态。
- 独立 Activity 使用 `applyScreenInsets()` 处理系统栏、刘海和键盘；主文件页分别处理顶部工具栏及底部内容区域。
- 页面文案同时维护中文默认资源和 `values-en`，已有控件 ID 与导航参数保持稳定。协议名、品牌名等不可翻译资源只在默认资源中定义；端口号保持不分组的 ASCII 数字格式。
- Activity 背景由窗口主题绘制，避免页面根布局重复绘制同色背景。导航宿主使用 `FragmentContainerView`，从 `supportFragmentManager` 获取 `NavHostFragment.navController`，并验证 Activity 重建后仍保持正确目的地。

存储弹窗通过 `StorageSpaceHost` 在 IO 调度器读取容量，视图按 STARTED 生命周期渲染；销毁视图时取消读取。容量统一使用系统本地化格式，明确展示已用、可用和总容量。可用取 `StatFs.availableBytes`，已用为总容量减可用（包含系统和预留空间）；未挂载或无法访问时显示说明，不显示虚假的零容量或原始挂载状态。

## 目录页与分页

目录页的 `FileListObserver` 按 Fragment 生命周期持有分页内容适配器，目录页不添加加载状态头尾行。进入子目录销毁视图时断开适配器，释放行生命周期订阅；返回时绑定原适配器，不跨视图保留行回收池。

目录查询和分页收集由 Fragment 生命周期内的一次性任务持有，Paging 缓存属于 `FileListSearchViewModel.viewModelScope`。`bindView()` 绑定当前视图的列表、交互、权限及加载状态。返回不会重新收集或提交同一代分页；视图不存在时的排序等查询变化仍会更新分页，任务在 Fragment 销毁时取消。

目录观察器在 Fragment 生命周期内订阅文件任务的完成事件，适配器首次收到含至少一个条目的分页更新后开始消费。每个事件只刷新保留的适配器一次，视图暂时销毁时仍能接收变更。刷新不依赖 Activity 的结果回调，也不弹出 Toast。任务如何产生完成事件见[文件操作与任务](file-operations.md)。

网格行使用纵向布局和图标叠层，避免返回时对每个可见单元重新运行约束求解，并保留最小高度和两行文件名。路径栏保留未变化的前缀按钮，仅增删变化的后缀；路径编辑框的内容不变时不重复设置文字。路径只由处于 RESUMED 的页面发布；预览父页不会替换子目录路径，取消返回后重新发布子目录路径。

`ListWithState` 用 `ViewStub` 延迟创建首次显示的加载、空状态和错误面板。面板创建前后使用同一个重试动作，控件 ID 保持不变。目录权限检查在 IO 调度器解析文件系统工厂，权限弹窗在主线程等待当前视图恢复到 RESUMED 后显示。文件行绑定仅在文本变化时调用 `setText`，避免回收行的重复测量。

所有目录页共用的工具栏菜单由 `MainActivity` 持有一次，新建和粘贴动作路由到当前主导航目录，避免 Fragment 转场期间重复贡献菜单。粘贴状态在剪贴板变化和窗口恢复焦点时更新，剪贴板监听只在 Activity STARTED 期间注册。

common-ui-list 回调通过 `bindingAdapterPosition` 或 `viewholder` 从当前 adapter 的 `ItemHolderProvider` 获取条目，无效位置返回空时结束回调。宿主的 `GiantDialogFragment` 直接继承原生 `DialogFragment`，实现结果回传接口并在销毁视图时清理绑定。

## 界面与目录回归

界面改动后检查文件列表与网格、抽屉、连接列表及表单、插件列表及详情、后台任务、root、设置、关于页、文件操作弹窗和图片浏览。至少覆盖浅色和深色、窄屏和横屏、大字号，以及表单打开键盘的状态。

`FileListMenuTest` 覆盖转场首帧菜单唯一性及新建操作作用于当前子目录。`ListStatusPanelTest` 覆盖加载、空状态、内容之间的切换，以及错误面板延迟创建后的重试回调；`FilePermissionDispatcherTest` 验证 IO 调度器上的权限检查与系统存储权限状态一致。

`FileListNavigationLifecycleTest` 覆盖列表和网格的行生命周期释放，以及进入子目录后返回的滚动位置恢复。用例从应用缓存目录启动。`FileGridNavigationTest` 覆盖切换网格、进入子目录、系统返回三次及图标菜单绑定。连接 Android 设备或启动模拟器后，在仓库根目录运行相关用例。

```sh
./gradlew :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.storyteller_f.giant_explorer.control.FileListNavigationLifecycleTest,com.storyteller_f.giant_explorer.control.FileGridNavigationTest,com.storyteller_f.giant_explorer.control.FileListMenuTest,com.storyteller_f.giant_explorer.control.ListStatusPanelTest,com.storyteller_f.giant_explorer.control.FilePermissionDispatcherTest
```
