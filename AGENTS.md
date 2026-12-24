# 本工作区怎么构建（已在 iPhone 16 Pro / iOS 17.2.1 / roothide 上实测）

仓库是 [aichihongluobudetuzi/AntForestTrollFools](https://github.com/aichihongluobudetuzi/AntForestTrollFools)：
一个 **TrollFools 注入用 dylib**（支付宝蚂蚁森林），不是 Theos 插件，不用 MobileSubstrate/CaptainHook，
所有私有类都靠 `NSClassFromString` 在运行时取，不需要私有 SDK 或私有 framework。

## 结论：真实的构建入口是 Makefile，唯一入口

- `Makefile` 的 `SOURCES` 就是当前全部代码：
  `PortEntry.m antforest/AntForestManager.m antforest/StepSimulator.m antforest/DebugTool/Tool.m antforest/DebugTool/UIView+Toast.m`
  （真正的 `__attribute__((constructor))` 入口在 `PortEntry.m` 末尾的 `installHooks`）
- 过期的 `antforest.xcodeproj`，以及不参与构建的 `antforest/antforest.mm`、
  `DebugTool/BgRun.m`、`DebugTool/XMLReader.m`（连 `.h`）已在 2026-12-24 删除，
  需要时从 git 历史取回。不要再按 Xcode 工程判断构建内容。

## 设备上没有 xcrun/make，Makefile 不能直接跑

Makefile 用 `xcrun --sdk iphoneos --find clang` 取工具，本机没有 xcrun 也没有 make。
直接调用工具链的 clang（PATH 里已就绪，`SDKROOT` 已指向 iphoneos18.5）：

```sh
cd "$APELIN_PROJECT_ROOT"
OUT="$(mktemp -d "${TMPDIR:?}/af.XXXXXX")"   # 必须是 $TMPDIR 或项目内目录，见下面的坑
SRC="PortEntry.m antforest/AntForestManager.m antforest/StepSimulator.m antforest/DebugTool/Tool.m antforest/DebugTool/UIView+Toast.m"
INC="-Iantforest -Iantforest/Headers/PSDJsBridge -Iantforest/Headers/PSDJsBridge/Protocol -Iantforest/DebugTool"
FR="-framework Foundation -framework UIKit -framework QuartzCore -framework CoreGraphics -framework WebKit"

clang -target arm64-apple-ios15.0  -fobjc-arc -dynamiclib $SRC $INC $FR -o "$OUT/af-arm64.dylib"
clang -target arm64e-apple-ios15.0 -fobjc-arc -dynamiclib $SRC $INC $FR -o "$OUT/af-arm64e.dylib"
lipo -create "$OUT/af-arm64.dylib" "$OUT/af-arm64e.dylib" -output "$OUT/AntForestPort-v3.3.4-test8.dylib"
```

iOS 14 变体同理，把 `ios15.0` 换成 `ios14.0`，产物名加 `-iOS14`。
签名（要装到设备/交给 TrollFools 时）：`ldid -S <dylib>`。

## 坑

- **产物不要写到 `/var/tmp`**：shell 视角的 `/var/tmp` 与链接器视角不同，`ld` 报
  `ld: open() failed, errno=2 for '/var/tmp/...'`。用 `$TMPDIR` 或项目内目录。
- 只有警告，没有错误：`windows`、`unarchiveObjectWithData:`、`WKPreviewElementInfo`、
  `UIActivityIndicatorViewStyleWhiteLarge` 弃用警告，以及私有头 `RVKJsBridge.h` 的
  `hash` 属性类型警告，都可以忽略。
- 链接产物只依赖 Foundation / UIKit / QuartzCore / CoreGraphics / WebKit / libobjc / libSystem /
  CoreFoundation，没有任何私有库；`filetype=MH_DYLIB`，`minos` 取决于 `-target`。
- 六个 `tests/*.sh` 检查脚本全部通过（`check_ocean_task_paths.sh` 里断言产物名的两行已在
  2026-12-24 改成 `$(VERSION)$(BUILD_TAG).dylib`）。本机没有 make，逐个 `sh tests/xxx.sh` 跑。
- `LatestBuild` 是指向作者 Mac 上 `DerivedData` 的相对软链，在本机是断链，忽略它。

## 已验证到什么程度

- 五个源文件语法编译、arm64/arm64e 链接、lipo 合成、iOS14 目标：全部 exit 0。
- 把同一份源码静态链进测试可执行文件并运行（`ldid -S` 后），构造入口真实执行并输出
  `[AntForestStepSim] hooked CMPedometerData.numberOfSteps` 与
  `[AntForestPort] Bridge and controllers hooked safely.`，进程不崩溃。
- **未验证**：真正注入支付宝后的行为。`dlopen` 一个放在 App Group 可写目录里的 dylib 会被沙盒
  拒绝 mmap（`file system sandbox blocked mmap()`），本机无法用 dlopen 方式加载验证；
  实际验证只能靠 TrollFools/注入进支付宝。

## 在 Apelin 里构建/安装需要补什么（尚未做）

- `apelin-project.json` 是 Apelin 自己的文件（已被 git 忽略），要加：
  `"external": {"script": "apelin/build.sh", "interpreter": "sh"}`
- 构建脚本要按 roothide/rootless 用 `$APELIN_ARCHITECTURE` 决定架构（roothide 只需 arm64e），
  `ldid -S` 签名，并在 `$APELIN_PACKAGE_DIR` 里写出**恰好一个 .deb**，布局为
  `$APELIN_PREFIX/Library/MobileSubstrate/DynamicLibraries/AntForestPort.dylib` + 同名 plist
  （过滤器 `com.alipay.iphoneclient`，可照抄 `antforest/Package/Library/MobileSubstrate/DynamicLibraries/antforest.plist`）。
- 注意：本工程的原生形态是 TrollFools 注入的裸 dylib，deb 走 MobileSubstrate 加载路径，
  只有装了 ellekit 一类注入器且设备上有支付宝时才有意义。

## CI（.github/workflows/build.yml）

- 版本号不再写死：工作流从 `Makefile` 的 `VERSION`/`BUILD_TAG` 解析产物名，产物名、artifact 名、Release 标题全部由它推导；`VERSION` 自带 `v` 前缀。
- Release 说明取自 `.github/release-notes.md`（不存在则用 `--generate-notes`），发版前改这个文件。
- tag 形如 `*-test*` 自动标预发布；tag 与 Makefile 版本不一致只告警，不失败。
- 该工作流只能在 GitHub 的 macOS runner 上跑，本机无法验证。
