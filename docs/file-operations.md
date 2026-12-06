# 文件操作与任务

## 执行与目标校验

后台复制、移动、删除和插件文件任务统一在服务的协程作用域中执行。`FileOperationEventBus.shared` 在任务结束时广播列表失效事件，失败和取消也会广播，以覆盖部分文件变更。目录页刷新由[目录观察器](ui.md#目录页与分页)负责。

文件操作的目标校验按 URI 路径规范化点段和重复斜杠，保留路径字符，并分别比较 scheme、authority 和存储树。不要使用宿主系统的 `java.io.File` 路径分隔符，使 Windows 本地测试与 Android 保持一致。

`FileOperationHost` 在应用的串行协调调度器上维护按任务编号隔离的不可变快照。快照包含操作类型、处理项、目标目录及数量是否已知，插件未报告数量时使用不定进度，不显示虚假的百分比。每次操作使用新编号，相同编号不会重复执行；弹窗通过参数记录编号，重建后订阅该任务，关闭一个弹窗不会清除其他任务状态。删除保持原始 URI，在服务内串行执行并重新检查存在性、文件类型和目录内容；已不存在的目标按成功处理并明确提示无需重复删除。权限失败且文件仍存在时保留失败结果，零字节文件使用数量进度。

## 窗口归属与任务弹窗

文件列表窗口提交的文件操作保留 UUID 任务键，并携带密封的 `FileTaskOrigin.Window` 身份，Activity 重建后仍保存该身份。只要该窗口仍有任务请求显示弹窗（包括已完成的结果），任务 Host 就会以原子方式拒绝该窗口的再次提交。`FileTaskDialogState` 使用 `Idle` 或 `Showing(taskKey)` 表示状态，不使用可空状态字段。每个 Activity 根据持久任务状态推导自己的弹窗，其他窗口无法消费其显示请求。关闭结果或选择后台运行会释放窗口，任务完成本身不会。返回键和点击外部区域不会关闭任务弹窗。非窗口服务调用方使用显式 `Detached` 来源，不请求 Activity 弹窗。

文件操作弹窗统一显示状态标题、处理项与目标目录、进度、保留到结束后的数量/容量摘要，以及按需展开的详情。正文可滚动，底部取消和关闭操作固定。取消先进入 CANCELLING，执行线程确认退出后才进入 CANCELLED；已经提交的文件更改不回滚。计算和文件处理回调检查任务取消状态。后台运行期间保留任务快照，但不会在返回首页时重新弹出；后台任务成功、失败或取消后自动清理快照。

## 状态与设备回归

状态测试覆盖复制、移动、删除和插件的准备、运行、停止中、成功、失败、取消，含无操作、零字节、空目录和混合目录。设备测试覆盖实际文件读写、源文件消失、目标失效、不可删除文件、实际取消、窗口隔离，以及浅色和深色、小屏和大字号的弹窗渲染。连接 Android 设备或启动模拟器后，在仓库根目录运行以下命令。

```sh
./gradlew :app:testDebugUnitTest :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.storyteller_f.giant_explorer.service.FileOperationStateMatrixTest,com.storyteller_f.giant_explorer.control.FileOperationDialogStateTest,com.storyteller_f.giant_explorer.control.FileTaskWindowDialogTest,com.storyteller_f.giant_explorer.control.FileDeletionNavigationTest,com.storyteller_f.giant_explorer.service.FileOperationRegressionTest
```

弹窗窗口重建用例以应用缓存目录作为起始目录。真实触摸点击前等待目标状态渲染和按钮位置稳定，避免权限浮层和弹窗移动干扰。

弹窗状态截图由设备测试写入应用外部图片目录的 `file-task-states/`，属于测试产物，不提交到仓库。
