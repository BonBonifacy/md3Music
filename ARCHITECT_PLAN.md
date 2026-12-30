# `rust-local-force-fork` 上游同步计划

## 🎯 Project Overview & Scope

### 目标与验收标准

| 编号 | 场景 | 可观察结果 |
| --- | --- | --- |
| AC-01 | 将 `zzyoxml/md3Music` 的 `rust-local-force` 同步至 fork | 合并提交有原 fork `bdbaaf39` 和本轮上游 `fdfbb532` 两个父提交。自动合并纳入自 `3b02875d` 起的源码变化和 fork 独立改动。 |
| AC-02 | 从本地或下载文件读取内嵌歌词 | 完整读取 MP3 USLT 首字符及增强 LRC 时间戳，保留 SYLT 兜底。跳过大封面和填充区，继续读取 MP3/FLAC 歌词。 |
| AC-03 | Android 加载仓库提供的四种 ABI 库 | 每份库均由合并后的同一份 Rust 源码构建，且导出服务启停、下载标签、频谱 FFI 和 Android 频谱 JNI 接口。32 位和 64 位的方法通道整数均可解码。 |
| AC-04 | 使用 fork 下载、播放页、设置及单独的 Impeller 构建入口 | 自动合并后仍可从原入口访问。Impeller 构建检查下载标签与频谱导出。 |

### 范围与非目标

本轮交付为本地同步提交、四种 ABI 的现有预编译库及回归验证。上游播放器、设置、Windows 音频和构建改动随快照进入分支。正式发版与应用商店部署由现有流程触发。

### 当前实现与推荐设计

- Git 共同祖先为 `899d094b`，此处缺少上一份公开快照。上一轮合并提交 `bdbaaf39` 的第二父提交 `3b02875d` 已进入 fork，且其树包含上轮公开导出状态。以该提交为内容基线执行三方合并，并将 `fdfbb532` 记录为新合并提交的第二父提交。
- `git merge-tree` 预演显示 `lib/core/utils/local_lyric_loader.dart` 及 `android/app/src/main/jniLibs/` 四份库发生冲突。Dart 采用上游的 USLT/SYLT 解析入口，继续使用 fork 的随机访问策略跳过大封面。`LocalLyricLoader.loadForAudio` 与 `loadForSongAsync` 保持原调用契约。
- `lib/core/services/download/rust_tag_writer.dart` 通过 FFI 使用 `kugou_api_server/rust/src/audio_tags.rs`。上游 `SpectrumService` 分别通过 Dart FFI 与 `SpectrumPlugin.kt` JNI 使用 `src/spectrum.rs`。合并后的 `src/lib.rs` 与 `Cargo.lock` 作为四 ABI 构建输入，按库的 ELF 类型和动态导出验证结果。
- Kotlin 将两种方法通道整数转为 `Long`。停止采集时等待正在执行的 JNI 投递结束，Dart 收到回执后释放该次采集状态。Windows 沿用 WASAPI 通道。

### 关键决策与计划状态

Ready。使用已确认的上游引用和内容基线完成同步。旧 [下载实施计划](ARCHITECT_PLAN.downloads.md) 按原内容归档，Git blob 与合并前一致。

频谱回归发现原代码会在已处于前台时收到 `inactive` 事件立即重绑，断流检测随后又重绑一次。改为根据前后台切换决定是否重绑，可见失焦期间继续监测断流。

### 2026-12-03 续同步

状态为 Ready。GitHub 上的 fork 分支与本地均为 `1d3191e3`，上游分支为 `91dca89a`。上游公开导出的历史与上轮 `fdfbb532` 分叉，直接按 Git 共同祖先合并会混入更早的导出差异。使用 `fdfbb532` 作为三方合并的内容基线，合并提交的父提交为 fork 原分支头和本轮真实上游提交。

| 编号 | 场景 | 可观察结果 |
| --- | --- | --- |
| AC-05 | 同步本轮公开源码 | `rust-local-force-fork` 包含 `91dca89a`，分支历史保留 fork 原有提交。跟踪的 ALAC 分发库随上游更新，本机编译中间产物不纳入本轮。 |
| AC-06 | 读取本地歌词和打开下载管理 | 上游 M4A 歌词与过期缓存刷新生效，保留 fork 的大标签读取及 SYLT 回退。设置页保留上游玻璃顶栏和 fork 下载入口，应用依赖锁记录新增的本地 `prism_ui`。 |
| AC-07 | 推送 fork 分支并触发构建 | `BonBonifacy/md3Music` 远端分支指向同步提交，`Android Impeller Build` 记录同一提交 SHA。 |

三方预演仅在 `lib/core/utils/local_lyric_loader.dart` 和 `lib/modules/settings/settings_page.dart` 发现冲突。歌词合并复用 `_readMp4Lyrics` 与现有大小限制；设置页同时应用 `GlassTopMask` 与 `openDownloads`。`kugou_api_server/rust` 和 app 内四 ABI 的 `libkugou_server.so` 在此轮上游快照间一致，继续使用 fork 已验证的版本。

### 2026-12-04 续同步

状态为 Ready。fork 的本地和远端均为 `7ff86106`。上游以新的公开快照 `db629466` 替换历史，以上轮已同步快照 `91dca89a` 为内容基线，三方合并预演无冲突。

静态分析发现自动合并生成两个 `AppBar.actions` 参数。将 fork 的下载按钮追加到上游列表，保留搜索与播放页预览各自的显示条件。

| 编号 | 场景 | 可观察结果 |
| --- | --- | --- |
| AC-08 | 同步新的公开快照 | 合并提交保留 `7ff86106` 和 `db629466` 两个父提交，合入设置导航、歌词渲染和 Android 图标变动。 |
| AC-09 | 从新设置页进入 fork 下载管理 | `SettingsPage` 的下载按钮仍调用 `openDownloads`，设置跳转、下载页、桌面标签及歌词渲染回归通过。 |
| AC-10 | 推进远端并触发构建 | 远端分支和 Android Impeller Build 运行记录均指向本轮合并提交。 |

### 2026-12-05 续同步

状态为 Ready。以上一轮公开快照 `db629466` 为内容基线，将 `85d695d` 合入本地与远端一致的 `5751a20f`。预演唯一的文本冲突位于 `README.md` 的工具链说明。

首轮测试发现 `library_header_layout_test.dart` 的既有 `find.byType(SwitchListTile)` 同时匹配扫描菜单的两个开关。按「过滤不超过 60 秒的音频」定位，继续核对滚动、开关、扫描与焦点。

| 编号 | 场景 | 可观察结果 |
| --- | --- | --- |
| AC-11 | 合并横屏导航和 Windows 玻璃启动改动 | 合并提交包含 `5751a20f` 和 `85d695d`。`ResponsiveScaffold` 采用上游导航栏宽度行为，`SettingsPage` 继续提供下载入口。 |
| AC-12 | 核对构建与文档 | README 区分上游验证环境与 fork 的 Impeller 版本，相关 Flutter 回归及 PowerShell、Android 样式文件检查通过。 |
| AC-13 | 推进 fork 并触发 Android 构建 | 远端分支头和 Android Impeller Build 运行使用同一提交。 |

### 2026-12-06 续同步

状态为 Ready。以上一轮公开快照 `85d695d5` 为内容基线，将 `5410c892` 合入本地与远端一致的 `57dc9538`。三方预演无冲突，涉及桌面图标和两种播放页的横屏布局。

首轮横屏测试有 4 项断言失败。上游允许封面按高度缩放，旧断言仍要求封面与进度尺同宽。顶栏断言按 4:6 计算内衬，当前默认采用 1:1。更新既有测试，继续验证封面正方形及水平居中、曲名与进度尺等宽，以及顶栏与实测左栏共享比例内衬。

| 编号 | 场景 | 可观察结果 |
| --- | --- | --- |
| AC-14 | 同步 Android 桌面图标 | `AppIconService.variants`、`MainActivity.ICON_ALIASES`、Manifest 和图标资源对应。既有模式键继续可读。 |
| AC-15 | 同步横屏播放器并保留 fork 入口 | 两种播放页保留 `DownloadSongAction`，设置打开 `openDownloads`，相关验证通过。 |
| AC-16 | 发布并触发构建 | 合并的父提交是 `57dc9538` 与 `5410c892`，远端分支与 Android Impeller Build 使用同一 SHA。 |

### 2026-12-13 续同步

Ready。实际共同祖先为 `ee42b7a5`，沿用上次第二父提交 `5410c892` 作内容基线，避免重复合入公开导出。AC-17 要求从 `9384a5ed` 接入 `b9ab13ed`，保留下载回调、选择器状态清理及设置搜索。AC-18 要求 Flutter 3.47.9 可解析新增的 flutter_localizations 和 material_ui 1.12.0，相关回归通过。AC-19 要求远端分支与 Impeller push 运行一致。

### 续同步 184fba8d

Ready。上轮合并 771bc456 已推送，暂停解除后在仅修改工作流注释的 98cd0e1f 手动启动了 [Impeller 构建](https://github.com/BonBonifacy/md3Music/actions/runs/49075703956)。本轮从 98cd0e1f 出发，实际共同祖先 57389834 缺少公开导出，以已同步快照 b9ab13ed 预演合并。

AC-20 保留设置页预测返回、下载入口和歌曲署名及下载元数据接口。AC-21 四份 Android 库均使用同时包含 concept 和 audio_tags 的源码，保留既有导出。AC-22 合并提交推送后核对同一提交的 Impeller 运行。

首轮 Flutter 1104 通过、17 跳过、25 失败。胶囊已显示歌词按钮，过渡层仍收起按钮导致标题横跳 20px。S22 增加两端等宽占位，长标题逐帧扣除实测省略截断宽度变化，并保留实际位移上限。发现页编辑用例固定基础五模块，独立默认布局测试仍覆盖概念卡片。同步安全提示文案断言、歌词烘焙计时及桌面歌词定时器清理。

### 2026-12-21 续同步

Ready。以 a57f1804 的第二父提交 184fba8d 为公开快照基线，合入 265be2f0。AC-23 保留下载入口与 Android 停止回执保护，接入上游频谱缓冲复用、AutoMix 和歌词更新。AC-24 核对双亲、远端和同 SHA 的 push 构建。

### 2026-12-30 续同步

Ready。AC-25 以 265be2f0 为内容基线合入 d2ead1c4，保留歌单全部下载、管理、TV 和普通模式下载所选，保持歌词按钮常显。AC-26 远端 fork 以 69cf3a79 和本轮上游为双亲并触发 Impeller。沿用上轮 SDK 和缓存，不改本地 rust-local-force。

## ⚙️ Pre-requisites & Hidden Dependencies

沿用 V03 的 Rust、NDK 和 Flutter 环境。三份上游库冲突，i686 也需一同重建，防止旧库缺少新路由。仅在编译及导出检查通过后替换库。上游附带的空白问题与本地调整分开检查。

### 环境与依赖

- 工作目录 `D:\Projects\md3Music`，Shell 为 PowerShell。Rust 使用仓库 `rust-toolchain.toml` 的 `1.95.0`，Android 使用 `android/app/build.gradle.kts` 的 NDK `28.2.13676358`，按 `scripts/tasks/android.ps1` 的 API 21 编译设置构建四个目标。
- Flutter 使用 Impeller 工作流固定的 `3.47.9` 和已有 `pubspec.lock`，通过 `flutter pub get --enforce-lockfile`。Rust 与 Flutter 使用工作区内的独立工具目录。Gradle 版本为 `9.3.1`，本地使用 JDK 17。

### 边界条件与失败模式

- 仅任取一方的 `.so` 会缺失标签或频谱接口，两种调用方共享同一库。先完成四 ABI 构建和符号比对，再替换已跟踪的库。
- 大封面或填充区可能让歌词帧位于 16 MiB 之后。按 ID3 帧长度和 FLAC 块长度定位，校验文件范围并限制缓冲量。保留有效的旧编码、USLT 优先级及 SYLT 回退。
- 两条分支的锁文件分别加入 `lofty` 与 `realfft`。使用 `--locked` 验证同一依赖树可以构建和测试。Android 方法通道可能将指针地址编码为 `Integer` 或 `Long`。

### 续同步的依赖与失败模式

- 续用 `.github/workflows/build-android-impeller.yml` 固定的 Flutter 3.47.9 和既有 NDK 配置。在根目录执行 `flutter pub get` 更新应用锁文件，再执行 `flutter pub get --enforce-lockfile` 验证。
- 上游 ALAC 库的分发路径为 `third_party/just_audio/android/src/main/jniLibs/`，`jni/obj/` 和 `jni/libs/` 是 NDK 中间产物和重复输出。新出现的 `.dart_tool/` 缓存含构建机的绝对路径，同步时从合并树排除。
- 通过普通快进推送保护远端并发修改。工作流限定了 fork 分支与路径，推送后按新提交 SHA 查运行记录，避免把上一轮或其他分支的运行算作本轮。

本轮 `pubspec.yaml` 增加 `assets/icon-contributions/` 资源目录，依赖版本继续使用已有锁文件和 Flutter 3.47.9。远端分支使用 GitHub 连接按预期旧 SHA 快进，分支移动前先核对 Git 文件树。

12 月 5 日的验证使用仓库根目录、PowerShell 和已缓存的 Flutter 3.47.9（Dart 3.13.7）。README 的 Rust 版本由 `kugou_api_server/rust/rust-toolchain.toml` 和 `build_desktop.ps1` 确认。Windows 玻璃效果涉及首屏就绪和空闲计时，使用 `glass_layer_startup_test.dart` 验证启用与超时路径。

12 月 6 日沿用 Flutter 3.47.9 和现有锁文件。本轮图标模式从 `SettingsRepository` 读取，通过 `com.md3music.md3music/app_icon` 调用 Android 的别名切换。图标测试覆盖模式、预览资源和别名的对应关系，Android 构建验证资源打包。

### 2026-12-21 续同步

停止期间可能重新启动。停止轮询后同步释放本次 Dart 输出缓冲，收到停止回执后仅释放旧 Rust 状态。远端分叉时停止推送并重新核对。

### 本轮边界

预演树 100387fe 有十处文件冲突。上游已删除歌词按钮淡出参数，改用其常显实现。歌单多选已分为两种工具栏，需共用下载操作。公开树缺少 test_suites.dart 和 check_test_hygiene.dart，保留公开树可执行的回归路径。推送前检查分支未分叉。

## 🗺️ Step-by-Step Execution Roadmap

### 合并与兼容性修复

进入条件是上游引用已获取，退出条件是所有合并冲突都有可验证的处理结果。

- [x] S01 应用基于 `3b02875d` 的合并树，并将 `fdfbb532` 作为合并父提交，满足 AC-01。
- [x] S02 在 `lib/core/utils/local_lyric_loader.dart` 配合上游的 USLT/SYLT 解析保留大标签读取，满足 AC-02。
- [x] S03 让 Android 频谱桥接与重建的四份 `jniLibs` 使用一致的接口，在 Impeller 工作流检查导出，满足 AC-03、AC-04。
- [x] S04 运行现有回归及提交前检查，满足 AC-01 至 AC-04。

| 步骤 | 依赖 | 文件或符号 | 实施要点与契约 | 完成条件 | 验证编号 |
| --- | --- | --- | --- | --- | --- |
| S01 | 上游引用 | Git 合并树 | 以上次公开快照为共同内容来源 | Git 父提交与目标一致，保留两方单独改动 | V01 |
| S02 | S01 | `LocalLyricLoader` | ID3/FLAC 随机读取及文本完整性 | 大封面与既有格式回归通过 | V02 |
| S03 | S01 | `Cargo.lock`、`spectrum_service.dart`、`SpectrumPlugin.kt`、`jniLibs`、`build-android-impeller.yml` | 兼容两种整数编码与 FFI 采集状态生命周期 | 4 份库按锁构建且导出服务、标签和频谱接口 | V03、V04 |
| S04 | S02、S03 | Flutter/Rust/CI | 检查既有调用入口与合并提交 | 按验证矩阵记录可复现的结果 | V01 至 V05 |

### 续同步与构建触发

进入条件为本地工作区清洁、上游和 fork 分支头已确认。退出条件为合并提交已推送，且远端运行记录与提交 SHA 一致。

- [x] S05 以上轮公开快照为基线合并本轮上游源码，满足 AC-05。
- [x] S06 合并 `LocalLyricLoader` 的 MP4 入口与 MP3/FLAC 回退路径，满足 AC-06。
- [x] S07 合并 `SettingsPage` 顶栏与下载导航，满足 AC-06。
- [x] S08 更新 `pubspec.lock` 中 `prism_ui` 的依赖解，满足 AC-06。
- [x] S09 推送 `rust-local-force-fork` 并确认 Android 构建运行，满足 AC-07。

| 步骤 | 依赖 | 文件或符号 | 实施要点与契约 | 完成条件 | 验证编号 |
| --- | --- | --- | --- | --- | --- |
| S05 | 已获取快照 | Git 合并树 | 使用 `fdfbb532` 作为内容基线，过滤本机生成文件 | 同时保留两个真实父提交与分发库 | V06 |
| S06 | S05 | `LocalLyricLoader` | 先手动读取内嵌歌词，再执行有限大小的通用解析 | 大文件歌词和原有回退均通过 | V07 |
| S07 | S05 | `SettingsPage`、`openDownloads` | 保留玻璃修饰和原下载导航调用 | 设置页可编译、下载回归通过 | V07 |
| S08 | S05 | `pubspec.yaml`、`pubspec.lock` | 保留已锁定版本，解析新增依赖 | 严格锁校验通过 | V07 |
| S09 | S06 至 S08 | fork 远端与 `build-android-impeller.yml` | 普通推送触发工作流 | 远端提交和运行一致 | V08 |

### 2026-12-04 合并与回归

从已验证的预演树开始，退出条件为功能回归通过，远端提交与工作流运行相符。

- [x] S10 以 `91dca89a` 为内容基线，将 `db629466` 合并到 fork，满足 AC-08。
- [x] S11 使用 `test/modules/settings` 及相关现有测试验证设置、下载和歌词入口，满足 AC-09。
- [x] S12 推进 GitHub 的 `rust-local-force-fork` 并按合并 SHA 核对 Android 构建，满足 AC-10。

| 步骤 | 依赖 | 文件或符号 | 实施要点与契约 | 完成条件 | 验证编号 |
| --- | --- | --- | --- | --- | --- |
| S10 | 已获取快照 | Git 合并树 | 保留 fork 原提交和本轮上游父提交 | 发布的文件树与预演及已验证修改一致 | V09 |
| S11 | S10 | `SettingsPage`、`ResponsiveShell`、`openDownloads` | 检查设置与下载入口及新增的资源声明 | 锁校验、静态分析和相关测试通过 | V10 |
| S12 | S11 | fork 远端与 `build-android-impeller.yml` | 快进分支以触发 push 构建 | 分支头和构建使用同一 SHA | V11 |

### 2026-12-05 合并与验证

从已预演的合并树开始，以本地验证通过且远端触发成功为退出条件。

- [x] S13 合并 `85d695d` 并在 `README.md` 记录 fork 的实际构建版本，满足 AC-11、AC-12。
- [x] S14 验证横屏导航栏、Windows 玻璃启动、设置与下载入口，满足 AC-12。
- [x] S15 推进 fork 远端并核对 `Android Impeller Build` 的提交，满足 AC-13。

| 步骤 | 依赖 | 文件或符号 | 实施要点与契约 | 完成条件 | 验证编号 |
| --- | --- | --- | --- | --- | --- |
| S13 | 已获取快照 | 合并树、`README.md` | 保留下载说明，记录上游与 fork 的工具链版本 | 无冲突标记，父提交与预期一致 | V12 |
| S14 | S13 | `ResponsiveScaffold`、`glass_mode.dart`、`SettingsPage`、`windows.ps1` | 使用项目回归和语法检查 | 静态分析、相关测试与脚本检查通过 | V13 |
| S15 | S14 | 远端分支与 Impeller 工作流 | 快进更新并查询运行记录 | 分支头和运行 SHA 一致 | V14 |

### 2026-12-06 合并与验证

进入条件为快照和 fork 版本已确认。退出条件为合并树通过相关验证，且构建运行关联本轮提交。

- [x] S16 将 `5410c892` 的自动合并树应用到 fork，满足 AC-14、AC-15。
- [x] S17 运行图标、横屏播放器、设置和下载回归，满足 AC-14、AC-15。
- [x] S18 快进远端 `rust-local-force-fork` 并核对工作流 SHA，满足 AC-16。

| 步骤 | 依赖 | 文件或符号 | 实施要点与契约 | 完成条件 | 验证编号 |
| --- | --- | --- | --- | --- | --- |
| S16 | 已获取快照 | Git 合并树 | 以 `85d695d5` 为内容基线并保留两方父提交 | 树与预演及经验证的修改一致 | V15 |
| S17 | S16 | `AppIconService`、`FullPlayer`、`AmStyleFullPlayer`、`SettingsPage` | 验证图标映射、横屏交互及下载入口 | 静态分析、XML 和相关测试通过 | V16 |
| S18 | S17 | fork 远端和 Impeller 工作流 | 按原分支头确认快进，查 push 运行 | 远端分支与运行关联同一提交 | V17 |

### 2026-12-13 合并与验证

从干净的 fork 开始，冲突和编译问题解决后再快进远端。

- [x] S19 在 MainActivity.kt 与 settings_page.dart 解决冲突，满足 AC-17。
- [x] S20 更新 pubspec.lock 并验证 Flutter 集成，满足 AC-18。
- [ ] S21 推送合并提交并核对工作流，满足 AC-19。

| 步骤 | 依赖 | 文件或符号 | 实施要点与契约 | 完成条件 | 验证编号 |
| --- | --- | --- | --- | --- | --- |
| S19 | 无 | handleActivityResult、AppIconButton | 保留两方行为 | 无残余冲突 | V18 |
| S20 | S19 | pubspec.yaml | 检查同名导出与锁文件 | 无分析错误并通过回归 | V19 |
| S21 | S20 | origin/rust-local-force-fork | 普通推送，分叉时重新核对 | SHA 一致 | V20 |

### 合入 184fba8d

从干净工作区开始，按源码、构建验证和发布顺序执行。

- [x] S22 在 settings_page.dart、kugou_api_client.dart 和 lib.rs 合并双方入口，满足 AC-20。
- [x] S23 在 kugou_api_server/rust 编译并核验四 ABI，满足 AC-21。
- [x] S24 推送已验证的合并并检查工作流，满足 AC-22。

| 步骤 | 依赖 | 文件或符号 | 实施要点与契约 | 完成条件 | 验证编号 |
| --- | --- | --- | --- | --- | --- |
| S22 | 无 | openDownloads、getDownloadMetadataByAlbumAudioId | 保留上游新布局和 fork 接口 | 分析无错误、回归通过 | V21 |
| S23 | S22 源码 | android/app/src/main/jniLibs | 按 V03 构建 | 四架构导出完整 | V22 |
| S24 | S22、S23 | origin/rust-local-force-fork | 快进推送，分叉则复核 | 运行关联新提交 | V23 |

### 2026-12-21 续同步

- [x] S25 在 spectrum_service.dart 与 apple_lyrics_view_aux_scope_test.dart 解决冲突并回归，满足 AC-23。
- [x] S26 将双亲合并推送至 origin/rust-local-force-fork，满足 AC-24。

| 步骤 | 依赖 | 文件或符号 | 实施要点与契约 | 完成条件 | 验证编号 |
| --- | --- | --- | --- | --- | --- |
| S25 | 预演树 c9117329 | _stopCaptureAndReleaseFfi | 分离缓冲与原生状态的生命周期 | 回归通过 | V24 |
| S26 | S25 | rust-local-force-fork | 快进推送 | 分支与构建一致 | V25 |

### 12 月 30 日合并与发布

- [x] S27 在预演树解决冲突并验证下载与上游变更，满足 AC-25。
- [ ] S28 快进推送合并并核对构建，满足 AC-26。

| 步骤 | 依赖 | 文件或符号 | 实施要点与契约 | 完成条件 | 验证编号 |
| --- | --- | --- | --- | --- | --- |
| S27 | 预演完成 | playlist_page.dart、bottom_bar_morph_overlay.dart、stability-checks.yml 和测试 | 复用 M3EFloatingToolbarAction | 分析与回归通过 | V26 |
| S28 | S27 | origin/rust-local-force-fork | 普通推送，分叉则停 | SHA 与工作流一致 | V27 |

## 🧪 Verification & Testing Strategy

### 12 月 30 日验证

| 验证编号 | 对应步骤与验收项 | 场景或风险 | 工作目录与命令或操作 | 预期结果 | 状态与证据 |
| --- | --- | --- | --- | --- | --- |
| V26 | S27 / AC-25 | 接口、交互 | 根目录 PowerShell 按 V24 执行离线锁校验、分析、变更测试和下载回归 | 无错误和失败 | 通过。离线依赖锁校验通过，分析 0 错误、42 警告（含已有 assets/icons/ 缺失）。首批 1001 通过、5 失败，修复后相关复测 102 通过。第二批 956 通过、2 跳过。另见下方变体与 JVM 记录 |
| V27 | S28 / AC-26 | 远端 | 根目录 git log -1、git ls-remote origin 和 Actions | 双亲和运行匹配 | 推送前复核两端仍为 69cf3a79 和 d2ead1c4。推送后以该双亲合并 SHA 查询 GitHub Actions push 运行 |

### 12 月 30 日实施记录

- 公开树缺少内部测试脚本。默认分片排除 test/variants，因 depth_cover_host_layout_test 在默认模式主动抛错，改用 flutter test --no-pub --dart-define=MD3_FULL=true test/variants/full，12 通过、3 跳过。对含 skip: !kTvBuild 的 9 个文件使用 --dart-define=MD3_TV=true，26 通过、4 跳过。工作流 YAML 和变更的 Android XML 解析通过。
- 删除已由 setUp 替代的歌词预热调用，胶囊测试显式选纯色背景，下载页改用 M3E 进度组件。ControlledAudioService 补充 setEdgeSilenceSkipEnabled 后重跑调用方和移动路径的默认测试，336 通过、8 跳过。各批含重复用例，日志在本地 .tooling/sync30-*.log。
- JDK 21 和 JUnit 4.13.2 独立运行 just_audio 的 DefaultAudioSinkSourceTest、OffloadStallTrackerTest、SessionMetadataGenerationTest 共 12 项通过。Kotlin 2.0.21 编译 CoverBitmapSizing.kt 与从 Android 文件原样抽取的 coverWidgetBoxDp、uacEntityWIndex，另 6 项通过。未在本机完整构建 APK 或实机操作歌单。预演树外 git diff --check 通过，保留上游字体许可原文的行尾空格。

### 184fba8d 验证矩阵

| 验证编号 | 对应步骤与验收项 | 场景或风险 | 工作目录与命令或操作 | 预期结果 | 状态与证据 |
| --- | --- | --- | --- | --- | --- |
| V21 | S22 / AC-20 | Flutter 接口及交互 | 根目录 PowerShell 执行 flutter analyze --no-pub --no-fatal-infos --no-fatal-warnings 和 flutter test --no-pub，覆盖变更测试与下载 | 无错误 | 通过。140 个测试文件中 1291 项通过、17 项跳过。分析 0 错误、43 警告。依赖锁离线校验通过。与预演树比较无新增空白问题，保留上游三个文件的空白提示 |
| V22 | S23 / AC-21 | 原生库漂移 | 按 V03 的目标配置执行 cargo +1.95.0 test --locked、build --locked --release 与 llvm-readelf、llvm-nm | 四 ABI 接口齐全 | 146 项通过，7 项忽略。四库各 19 个导出与原库一致，两份 64 位库 LOAD 段按 16 KiB 对齐 |
| V23 | S24 / AC-22 | 发布 | 根目录 git ls-remote origin 并查 Actions | SHA 相同 | a57f1804 已推送，[构建 #11](https://github.com/BonBonifacy/md3Music/actions/runs/50611205974) 成功 |

### 2026-12-13 验证矩阵

| 验证编号 | 对应步骤与验收项 | 场景或风险 | 工作目录与命令或操作 | 预期结果 | 状态与证据 |
| --- | --- | --- | --- | --- | --- |
| V18 | S19 / AC-17 | 冲突 | 根目录 PowerShell 检查 git diff --cached --check 和回调次序 | 入口完整 | 通过。清除选择器状态后在受保护的 handleActivityResult 内优先转交下载回调，两个播放器保留下载入口，差异检查通过 |
| V19 | S20 / AC-18 | 依赖与回归 | 根目录 Flutter 3.47.9 执行 flutter pub get、flutter analyze --no-pub --no-fatal-infos --no-fatal-warnings 和 flutter test --no-pub 覆盖变更测试及设置、下载 | 无错误 | 锁文件离线校验通过。分析 0 错误、52 警告。变更测试、设置、下载页和横屏控件首轮 935 通过、2 失败。在 local_music_fab_clearance_test.dart 和 full_player_cover_switch_test.dart 初始化时调用 cancelNativeSyncProbeForTesting，避免桌面歌词周期定时器残留。两文件复测 5 项全通过，单独分析无问题 |
| V20 | S21 / AC-19 | 远端 | git ls-remote origin 和 Actions push 记录 | SHA 一致 | 771bc456 推送成功，fork 暂停期间未自动构建。解除后在注释更新 98cd0e1f 手动构建 #10 成功，原 push 条件未达成 |

### 验证矩阵

| 验证编号 | 对应步骤与验收项 | 场景或风险 | 工作目录与命令或操作 | 预期结果 | 状态与证据 |
| --- | --- | --- | --- | --- | --- |
| V01 | S01、S04 / AC-01 | 快照基线和冲突状态 | 根目录用 `git ls-files -u`、`git show --format=%P -s HEAD`、`git diff --check HEAD^1 HEAD` 检查 | 两个父提交正确，无未解决项 | 通过，基线 `3b02875d`，本轮 5 个冲突已处理，合并父提交为 `bdbaaf39` 和 `fdfbb532` |
| V02 | S02 / AC-02 | 普通和大标签 USLT/SYLT/FLAC | 根目录在依赖解析后执行 `flutter test test/core/utils/local_lyric_loader_test.dart test/core/utils/download_embedded_lyric_readback_test.dart` | 保留首字符、逐字时间、`=` 及 sidecar 回退 | 通过，含 ID3v2.3 去同步和大封面读回 |
| V03 | S03 / AC-03 | Rust 锁定依赖及 Android 导出 | 在 `kugou_api_server/rust` 按下方命令测试与构建，再用 NDK `llvm-readelf --dyn-syms --wide` 检查 `.so` | 四架构编译成功，服务、标签和频谱动态符号均存在 | 通过，Rust 测试退出码 0，四份库各有 19 个预期导出，两份 64 位库的 LOAD 段按 16 KiB 对齐 |
| V04 | S03、S04 / AC-04 | Impeller APK 与工作流 | 根目录解析 YAML，检查 Bash 和 PowerShell 脚本。依赖解析后执行 `flutter build apk --no-pub --release --flavor lite --split-per-abi --target-platform android-arm64 --android-project-arg=md3EnableImpeller=true` | 配置有效，包名、签名、渲染引擎及 JNI 检查通过 | 通过，APK 仅包含 arm64，启用 Impeller，v2 签名有效。包内库有 19 个预期导出，DEX 保留频谱 JNI 方法名与签名 |
| V05 | S04 / AC-04 | 下载和播放器入口 | 根目录运行稳定性工作流中的下载测试，运行 `test/core/services/spectrum*_test.dart` 和相关播放恢复、封面切歌测试。执行 `flutter analyze --no-pub --no-fatal-infos --no-fatal-warnings` | 测试通过，静态分析无错误 | 通过，120 项 Flutter 测试通过，静态分析 0 错误、48 个非阻断警告。上游 Windows DSP 单测也通过 |

V03 先执行 `cargo fetch --locked`。为 Android 目标设置 NDK clang 和 llvm-ar，链接器参数同 `scripts/tasks/android.ps1`。在已安装四个目标的 Rust 1.95.0 下执行以下 PowerShell 命令。

```powershell
cargo test --offline --locked
foreach ($target in @('aarch64-linux-android', 'armv7-linux-androideabi', 'i686-linux-android', 'x86_64-linux-android')) {
    cargo build --offline --locked --release --target $target
}
```

### 完成定义

合并提交包含两个父提交，四份原生库与源码一致。APK 检查覆盖本地构建和包内容，Android 真机播放与写入共享音乐库仍需设备验收。

本地 Gradle 原镜像返回无效 ZIP，改用 SHA-256 校验通过的官方 Gradle 9.3.1 包。构建中 `m3e_core` 依赖下载断连，使用隔离缓存内的临时 Maven 配置解析同版本依赖，构建后移除该配置。APK 为 `build/app/outputs/flutter-apk/app-arm64-v8a-lite-release.apk`，SHA-256 为 `11fc01cbd92f8877ae598a27ae9daaa27c0de30a7f4254fd97d3838b72badff1`。

### 续同步验证矩阵

| 验证编号 | 对应步骤与验收项 | 场景或风险 | 工作目录与命令或操作 | 预期结果 | 状态与证据 |
| --- | --- | --- | --- | --- | --- |
| V06 | S05 / AC-05 | 快照祖先、冲突与产物 | 根目录以 `git show --format=%P -s` 检查合并父提交，以 `git ls-files -u` 和 `git diff --check` 检查合并结果，并比较分发库的 Git blob | 两个父提交符合预期，冲突清零，分发库保留 | 合并路径与分发库检查通过。手工修改无空白问题，全量差异有 187 处与上游一致的空白提示 |
| V07 | S06 至 S08 / AC-06 | 内嵌歌词、下载导航、依赖 | 根目录在 Flutter 3.47.9 下执行下方命令 | 锁校验、分析和相关测试通过 | 通过，45 项测试，静态分析 0 错误、48 个警告和 246 个提示。锁文件只新增 `prism_ui`、`freezed_annotation` 和 `json_annotation` |
| V08 | S09 / AC-07 | 远端分支及构建触发 | 查远端分支头，再按该 SHA 查询 GitHub Actions 的 push 运行 | 提交一致且出现 Android Impeller Build 运行 | 通过，`7ff86106` 的 [Android Impeller Build #6](https://github.com/BonBonifacy/md3Music/actions/runs/47108197894) 已成功完成 |

```powershell
flutter pub get --enforce-lockfile --offline
flutter analyze --no-pub --no-fatal-infos --no-fatal-warnings
flutter test --no-pub --reporter expanded test/core/utils/local_lyric_loader_test.dart test/core/utils/download_embedded_lyric_readback_test.dart test/core/services/download test/data/repositories/download_repository_test.dart test/modules/download test/providers/download_provider_test.dart
```

离线锁校验需要先运行 `flutter pub get` 填充 Pub 缓存。

### 2026-12-04 验证矩阵

| 验证编号 | 对应步骤与验收项 | 场景或风险 | 工作目录与命令或操作 | 预期结果 | 状态与证据 |
| --- | --- | --- | --- | --- | --- |
| V09 | S10 / AC-08 | 快照基线与 fork 改动 | 根目录执行 `git merge-tree --write-tree --merge-base=91dca89a 7ff86106 db629466`，核对合并父提交和设置顶栏按钮 | 合并树保留双方变动 | 预演无文本冲突，顶栏修复通过回归，全量检查的 5 处空白提示均来自上游 |
| V10 | S11 / AC-09 | 依赖、新设置入口、既有下载和歌词 | 根目录使用 Flutter 3.47.9 及现有 Pub 缓存执行 `flutter pub get --enforce-lockfile --offline` 和 `flutter analyze --no-pub --no-fatal-infos --no-fatal-warnings`，再执行 `flutter test --no-pub --reporter expanded --concurrency=4 test/modules/settings test/modules/download/download_page_test.dart test/core/layout/responsive_shell_tab_toggle_test.dart test/widgets/apple_lyrics/renderers/lyric_sweep_fill_test.dart test/widgets/glass_switch_tile_test.dart` | 静态分析无错误，相关测试通过 | 通过。依赖锁校验成功，修复重复参数后静态分析 0 错误，343 项测试通过 |
| V11 | S12 / AC-10 | 远端分支和构建触发 | 获取远端分支头，并按提交 SHA 核对 Actions 的 push 运行 | 构建和分支使用同一提交 | 通过，`5751a20f` 的 [Android Impeller Build #7](https://github.com/BonBonifacy/md3Music/actions/runs/47268495156) 已成功完成 |

### 2026-12-05 验证矩阵

| 验证编号 | 对应步骤与验收项 | 场景或风险 | 工作目录与命令或操作 | 预期结果 | 状态与证据 |
| --- | --- | --- | --- | --- | --- |
| V12 | S13 / AC-11、AC-12 | 合并基线与 README | 根目录检查合并树和两个父提交，运行 `git diff --check` | 消除 README 冲突，发布的合并树一致 | README 已按分支工具链解决，差异检查通过 |
| V13 | S14 / AC-12 | 回归和构建文件 | 根目录用 Flutter 3.47.9 执行下方命令。用 PowerShell Parser 检查 `scripts/tasks/windows.ps1`，并解析 `res/values-v27` 和 `res/values-night-v27` 的样式 XML | 分析无错误，回归和语法检查通过 | 通过。全量分析 0 错误、49 个警告，测试文件分析无问题。修正扫描开关选择器后 53 项回归通过，PowerShell 和两份 XML 均有效 |
| V14 | S15 / AC-13 | 远端与构建触发 | 获取远端头并按合并 SHA 查询 push 运行 | 分支和构建 SHA 一致 | 通过，`57dc9538` 的 [Android Impeller Build #8](https://github.com/BonBonifacy/md3Music/actions/runs/47495304874) 已成功完成 |

```powershell
flutter analyze --no-pub --no-fatal-infos --no-fatal-warnings
flutter analyze --no-pub --no-fatal-infos --no-fatal-warnings test/modules/library/library_header_layout_test.dart
flutter test --no-pub --reporter expanded --concurrency=4 test/core/glass/glass_layer_startup_test.dart test/core/layout/responsive_layout_car_breakpoint_test.dart test/modules/library/library_header_layout_test.dart test/providers/theme_provider_nav_label_behavior_test.dart test/modules/settings/settings_navigation_test.dart test/modules/settings/settings_transition_test.dart test/modules/download/download_page_test.dart
```

### 2026-12-06 验证矩阵

| 验证编号 | 对应步骤与验收项 | 场景或风险 | 工作目录与命令或操作 | 预期结果 | 状态与证据 |
| --- | --- | --- | --- | --- | --- |
| V15 | S16 / AC-14、AC-15 | 合并与 fork 入口 | 根目录执行 `git diff --check`，核对预演树、合并父提交和下载入口 | 两个父提交正确，下载入口可编译 | 预演无冲突，差异检查及下载入口核对通过 |
| V16 | S17 / AC-14、AC-15 | 图标资源、横屏操作、设置和下载 | 根目录使用 Flutter 3.47.9 执行下方检查，并解析 AndroidManifest 与新增的图标 XML | 图标对应、静态分析无错误，相关测试通过 | 通过。更新横屏断言后复测 93 项通过。全量分析 0 错误、49 个警告，测试文件单独分析无问题，三份 XML 均可解析 |
| V17 | S18 / AC-16 | 远端和构建 | 查分支头，按 SHA 核对 Actions push 运行 | 构建 SHA 与分支头一致 | 通过，9384a5ed 的 Android Impeller Build 已成功，见 [GitHub Actions 运行记录](https://github.com/BonBonifacy/md3Music/actions/workflows/build-android-impeller.yml?query=branch%3Arust-local-force-fork) |

```powershell
flutter analyze --no-pub --no-fatal-infos --no-fatal-warnings
flutter test --no-pub --reporter expanded --concurrency=4 test/core/services/app_icon_service_test.dart test/widgets/full_player_landscape_controls_test.dart test/modules/settings/settings_navigation_test.dart test/modules/settings/settings_transition_test.dart test/modules/download/download_page_test.dart
flutter analyze --no-pub --no-fatal-infos --no-fatal-warnings test/widgets/full_player_landscape_controls_test.dart
```

### 2026-12-21 同步验证

| 验证编号 | 对应步骤与验收项 | 场景或风险 | 工作目录与命令或操作 | 预期结果 | 状态与证据 |
| --- | --- | --- | --- | --- | --- |
| V24 | S25 / AC-23 | 频谱、下载和上游变更 | 根目录 PowerShell 按 V21 分析并运行变更测试和 fork 回归 | 无错误及失败 | Flutter 3.47.9 离线锁检查通过，分析 0 错误、43 警告。62 个文件 744 项通过，AutoMixEqProcessorTest 另有 3 项 JVM 测试通过 |
| V25 | S26 / AC-24 | 远端同步 | 根目录 git log -1、git ls-remote origin 和 Actions | 双亲正确、同 SHA 触发 | 通过。69cf3a79 双亲为 a57f1804、265be2f0，远端一致，Android Impeller Build 成功 |

首轮 730 项通过、14 项失败。按 DiscoverGridMetrics.gridHorizontalPadding 将网格期望改为左右各 32，保留整行容器左右各 16。平台模拟在 Widget 测试返回前恢复，横屏布局测试通过偏好关闭听歌记录，避免退出时触发数据库计时器。复测见 V24。

SDK 原路径已失效。校验官方 SHA-256 后解压到 .tooling/flutter。根目录 PowerShell 设置 PUB_CACHE 为 .tooling/pub-cache 的绝对路径，使用 .tooling/flutter/bin/flutter.bat 运行 V21 命令。EQ 测试用 JDK 21、Media3 common 1.4.1、Guava 33.2.1-android、Android 36 和 JUnit 4.13.2 独立编译后通过 JUnitCore 执行。未在本地运行完整 Android 工程。
