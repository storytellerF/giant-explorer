# 开发与发布

## 本地构建与验证

使用 JDK 21 和 Android SDK API 37，通过仓库的 Gradle Wrapper 构建。依赖与插件版本集中维护在 `gradle/libs.versions.toml`，升级后同时验证 Debug、Release 与插件模块。配置 `ANDROID_HOME` 或本地 `local.properties` 的 `sdk.dir` 后，在仓库根目录执行以下命令。

```sh
./gradlew :app:assembleDebug :app:testDebugUnitTest :plugins:yue:yue-plugin:assembleDebug
./gradlew :app:lintDebug :app:detekt
```

普通 `detekt` 检查只读源码，可以与编译或其他只读分析一起运行；发现违规时仍按现有规则和 baseline 报告并失败。需要自动修复时显式执行以下命令。

```sh
./gradlew detekt --auto-correct
```

自动修复会改写源码，执行时应避免与读取或修改同一源码的编译、分析任务重叠。现有 `excludeCorrectable: false` 会让修复当次仍报告可修复违规并返回失败；修复后检查差异，并重新运行普通 Detekt、编译和测试。CI 使用普通检查，不依赖自动修复；Detekt 内部 AST 并行设置独立于自动修复，无需为此调整。

调试 APK 位于 `app/build/outputs/apk/debug/`。

## 开发专题

- [界面规范与目录导航](docs/ui.md)涵盖界面组件、目录分页、菜单及设备回归。
- [文件操作与任务](docs/file-operations.md)涵盖目标校验、窗口归属、任务弹窗及设备回归。
- [插件开发](plugins/README.md)涵盖 GEP 元数据、Yue HTML 打包、WebView 桥接和 Content Provider。

## 依赖更新

common-ui-list 系列的运行库、注解和 KSP 编译器共用 `gradle/libs.versions.toml` 中的 `commonUiList` 版本。升级后运行[界面与目录回归](docs/ui.md#界面与目录回归)及[文件任务回归](docs/file-operations.md#状态与设备回归)。

`.github/dependabot.yml` 每周一检查根 Gradle 多模块工程和 GitHub Actions。Gradle 更新统一合并为一组，GitHub Actions 更新单独合并为另一组；不再按 Gradle artifact 命名空间拆分。不自动合并，也不排除主版本升级。

这些分组用于常规版本更新；安全更新不受这些分组规则控制。本地维护的 AAR 不由 Dependabot 升级。配置合入默认分支后由 GitHub 执行，升级 PR 仍需通过构建与测试。

## CI 缓存

`.github/workflows/test.yml` 保留静态分析、单元测试、主应用编译与 GEP 内容检查。仅 `main` 的 push 运行允许三个作业写入 Gradle 缓存；PR 始终只读，恢复默认分支的兼容缓存。

三个作业分别覆盖 detekt 及规则插件、JUnit 测试运行时、Li/Yue 插件打包依赖，因此各自保存缓存，避免单一写入者遗漏其他检查的依赖。使用 `setup-gradle` 默认的缓存去重和成功后清理，不额外添加预热作业或重复的缓存 action。Release 的 tag 缓存不作为 PR 的缓存来源。

验证缓存策略时，先运行 main，再创建新的 PR。检查 Gradle 作业摘要中的恢复/保存条目，并通过仓库 Actions 缓存列表确认 `refs/heads/main` 下存在缓存、PR 未写入缓存。记录缓存总大小、各作业冷/热运行耗时和 Setup/Post Setup Gradle 耗时；后者包含恢复、清理及上传成本，不能仅以构建步骤耗时评估收益。冷/热运行应使用相同的构建配置；共享 runner 的耗时波动不代表缓存策略的稳定收益。

## 发布流程

主分支推送通过检查后，调用[共享构建](.github/workflows/build.yml)上传 Debug APK 和插件包。此构建不传入签名凭据。PR 只执行检查并只读恢复依赖缓存。

发布使用 `v*` 标签的 GitHub Release 后，[Release 工作流](.github/workflows/release.yml)从标签单独构建，关闭 Actions 缓存并执行以下步骤。

- 构建主应用 APK、Li 和 Yue 的 GEP 插件及 Yue HTML 插件包，并上传为 GitHub Actions 构建产物。
- 构建成功后，去掉标签的 `v` 前缀作为版本号，将 `giant-explorer-plugin-core` 发布到 Maven Central。

主应用签名需要配置 `SIGNING_KEY`（Base64 编码的签名文件）、`ALIAS`、`STORE_PASSWORD` 和 `KEY_PASSWORD` 仓库 Secrets。Maven Central 发布需要 `CENTRAL_USERNAME`、`CENTRAL_PASSWORD`、`GPG_PRIVATE_KEY` 和 `GPG_PASSPHRASE`。

本地发布插件核心库需要 JDK 21、Android SDK（API 37）和可用的依赖下载环境，在仓库根目录执行以下命令。

```sh
./gradlew :giant-explorer-plugin-core:publishToMavenLocal -PlocalUnsignedPublication=true
```

本地无签名模式不注册远端发布目标和签名附件，产物写入本地 Maven 仓库；也可使用 `sh publish-local.sh`。
