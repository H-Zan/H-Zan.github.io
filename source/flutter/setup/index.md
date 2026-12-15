---
title: 在 Mac 上配置 Flutter：从检查 PATH 到构建第一个应用
title_en: "Flutter on macOS: From PATH to Your First Build"
layout: column_article
column: flutter
code: FL-01
order: 1
date: 2026-12-15 10:01:00
read_time: 6 min
summary: 先用 Chrome 跑通计数器，再按需准备 Xcode 或 Android SDK。用静态分析、组件测试和平台构建定位问题。
tags: [Flutter, macOS, Xcode, Android]
---

{% callout info "验证环境 / Reference setup" %}
Apple Silicon · macOS 15.3 · Flutter 3.50.3 stable · Dart 3.14.3 · Xcode 16.4 · CocoaPods 1.16.2
{% endcallout %}

{% zh %}
第一次装 Flutter，我建议先在 Chrome 里点一下计数器的加号。看到数字从 0 变为 1，就知道 SDK、依赖和界面事件都能工作。接着只检查你要发布的平台，这样排查起来更快。
{% endzh %}
{% en %}
Start with Chrome. When tapping the plus button changes 0 to 1, you have exercised the SDK, dependency resolution and UI events. Then check the toolchain for each platform you plan to ship.
{% enden %}

## 1. 确认终端使用哪套 SDK / Locate the SDK

```bash
uname -m
command -v git
which -a flutter dart
```

{% zh %}
如果已经能找到两个命令，先看路径是否来自同一个 Flutter 的 `bin` 目录。Flutter 自带 Dart。若 Git 缺失，执行 `xcode-select --install` 后完成系统提示。按[手动安装指南](https://docs.flutter.dev/install/manual)下载 stable 压缩包，`arm64` 选 Apple Silicon，`x86_64` 先确认是否在 Rosetta 下运行。把解压后的 flutter 文件夹放到 `"$HOME/Tools"`，不要覆盖已有项目使用的 SDK。
{% endzh %}
{% en %}
Check whether both commands come from the same Flutter bin directory. Dart comes with Flutter. If Git is missing, run `xcode-select --install`. Follow the [manual installation guide](https://docs.flutter.dev/install/manual) for the stable archive matching your Mac. Check for Rosetta if you see x86_64. Place the extracted flutter directory under `"$HOME/Tools"` without overwriting an existing SDK.
{% enden %}

{% zh %}
使用 zsh 时，如果路径还没配置，把下面一行写入主目录的 `.zprofile`，按实际目录修改，然后新开终端并重启编辑器。已经在 `.zshenv` 配过的可以跳过。
{% endzh %}
{% en %}
For zsh, add this line to your home directory’s `.zprofile` if needed. Adapt the path, open a fresh terminal and restart the editor. Skip this if `.zshenv` already sets the path.
{% enden %}

```bash
export PATH="$HOME/Tools/flutter/bin:$PATH"
```

```bash
flutter --version
dart --version
flutter doctor -v
flutter devices
```

{% zh %}
在 VS Code 扩展面板安装 Flutter，检查 Dart 扩展是否也已启用。打开包含 `pubspec.yaml` 的项目根目录，右下角可以切换设备。
{% endzh %}
{% en %}
Install the Flutter extension in VS Code and check that Dart is enabled. Open the folder containing `pubspec.yaml` and select a device in the status bar.
{% enden %}

## 2. 第一次运行 / First run

```bash
flutter create --platforms=web,macos,ios,android flutter_check
cd flutter_check
flutter pub get
flutter analyze
flutter test
flutter run -d chrome
```

{% zh %}
保持终端运行，在 `lib/main.dart` 中找到计数器上方的提示文字，改成 `My first Flutter app`，保存后在终端按 `r` 热重载。数字应该保持不变。按 `R` 热重启，数字回到 0。按 `q` 退出，再运行 `flutter build web`，确认生成 `build/web/index.html`。
{% endzh %}
{% en %}
Keep the terminal open. Change the prompt above the counter in `lib/main.dart` to `My first Flutter app`, save and press `r` in the terminal. Hot reload should retain the count. Press `R` for a hot restart to reset it, then `q` to exit. Run `flutter build web` and check for `build/web/index.html`.
{% enden %}

## 3. 接入 Apple 平台 / Apple targets

{% zh %}
安装完整的 Xcode，首次打开时完成组件安装及许可确认。在 Xcode 设置里安装 iOS 模拟器运行时。如果 `xcode-select -p` 指向 CommandLineTools，可在 Xcode → Settings → Locations 中选择完整 Xcode 的命令行工具。使用原生插件时检查 CocoaPods，缺少时可用 Homebrew 安装 `brew install cocoapods`。
{% endzh %}
{% en %}
Install Xcode, finish first launch and add an iOS simulator runtime in Settings. If the developer path points to CommandLineTools, select Xcode in Settings → Locations. Check CocoaPods for native plugins. Homebrew users can install it with `brew install cocoapods`.
{% enden %}

```bash
xcode-select -p
xcodebuild -version
pod --version
xcrun simctl list runtimes
flutter build macos --debug
flutter build ios --simulator --debug
open -a Simulator
flutter devices
```

{% zh %}
用 `flutter run -d macos` 启动桌面版。要启动模拟器版，把 `flutter devices` 中的模拟器 ID 传给 `flutter run -d`。模拟器构建无需真机签名。真机调试还要在 Xcode 配置开发团队、信任设备并按提示开启开发者模式。
{% endzh %}
{% en %}
Use `flutter run -d macos` for desktop, or pass the simulator ID from `flutter devices` to `flutter run -d`. Simulator builds skip device signing. Physical devices require a development team, device trust and Developer Mode when prompted.
{% enden %}

## 4. 按需添加 Android / Android setup

{% zh %}
如果目标是 Android，在 Android Studio 的 SDK Manager 确认 SDK 路径。在 SDK Platforms 安装项目 compileSdk 对应的平台，Flutter 3.50.3 的示例使用 API 36。在 SDK Tools 里勾选 Build-Tools、Platform-Tools 和 Command-line Tools。使用虚拟机时还需 Emulator 和匹配芯片的系统镜像。
{% endzh %}
{% en %}
For Android, check the SDK location in Android Studio’s SDK Manager. Install the platform matching the project’s compileSdk, API 36 for our Flutter 3.50.3 project. Add Build-Tools, Platform-Tools and Command-line Tools. For virtual devices, add the emulator and a system image for your CPU.
{% enden %}

{% zh %}
用 VS Code 也能完成整个构建。先从 [Android 开发者网站](https://developer.android.com/studio#command-tools)下载 Command-line Tools，把解压目录内的 bin、lib 和 source.properties 放进下面的 latest 目录。本例在 Mac 上安装了 JDK 21。如果项目需要其他版本，先核对 Gradle 与 JDK 的兼容性。下面的 JDK 设置会作用于这台机器的 Flutter 项目。
{% endzh %}
{% en %}
You can build from VS Code with the [Android command-line tools](https://developer.android.com/studio#command-tools). Place the extracted bin, lib and source.properties inside the latest directory below. This example assumes JDK 21 is installed. Check compatibility with your Gradle version first, since the Flutter JDK setting applies across projects.
{% enden %}

```bash
export ANDROID_HOME="$HOME/Library/Android/sdk"
export PATH="$ANDROID_HOME/platform-tools:$ANDROID_HOME/cmdline-tools/latest/bin:$PATH"
export JAVA_HOME="$(/usr/libexec/java_home -v 21)"
flutter config --jdk-dir "$JAVA_HOME"
sdkmanager --sdk_root="$ANDROID_HOME" "platform-tools" "platforms;android-36" "build-tools;36.0.0" "ndk;28.2.13676358" "cmake;3.22.1"
sdkmanager --list_installed
```

{% zh %}
按提示逐项阅读许可。用 Android Studio 安装过对应组件的读者可直接从下面这一步开始。若只安装标准 SDK，doctor 可能仍提示有可选许可未接受。先看具体组件，再判断是否需要它。
{% endzh %}
{% en %}
Review the terms for each requested package. If Android Studio installed these components, start below. A standard SDK install can still leave optional licenses pending in doctor. Check which packages you need before accepting more terms.
{% enden %}

```bash
flutter config --android-sdk "$HOME/Library/Android/sdk"
flutter doctor --android-licenses
flutter doctor -v
flutter build apk --debug
```

{% zh %}
第一行按 SDK Manager 显示的位置调整。阅读并确认你同意的许可条款。构建成功后可在 `build/app/outputs/flutter-apk/` 找到调试包。要交互调试，从 Device Manager 启动虚拟机，再用 `flutter devices` 确认设备已连接。
{% endzh %}
{% en %}
Adjust the SDK path to match SDK Manager. Review the licenses and accept those you agree to. Look for the debug APK in `build/app/outputs/flutter-apk/`. Start an emulator in Device Manager and confirm it appears in `flutter devices` for interactive debugging.
{% enden %}

## 5. 在哪一步停下来的？ / Troubleshooting

{% zh %}
**找不到命令**。在系统终端和编辑器终端分别运行 `which -a flutter dart`。如果结果不同，先重启编辑器，再核对 VS Code 的 `dart.flutterSdkPath` 是否指向旧目录。
{% endzh %}
{% en %}
**Missing command.** Compare `which -a flutter dart` in both terminals. Restart the editor and check for an outdated `dart.flutterSdkPath` setting.
{% enden %}

{% zh %}
**CocoaPods 提示编码异常**。先执行 `locale`。如果终端没有使用 UTF-8，试运行 `export LANG=en_US.UTF-8` 后再执行 `pod --version`。有效时再写入 shell 配置。
{% endzh %}
{% en %}
**CocoaPods encoding warning.** Check `locale`. If necessary, try `export LANG=en_US.UTF-8` and rerun `pod --version` before persisting the change.
{% enden %}

{% zh %}
**依赖能下载，调试却连不上**。使用代理时，在现有 `NO_PROXY` 和 `no_proxy` 列表中保留原值并补上 `localhost,127.0.0.1,::1`。重开终端后检查 `flutter doctor -v` 的 Proxy Configuration。
{% endzh %}
{% en %}
**Downloads work but debugging fails.** If using a proxy, append `localhost,127.0.0.1,::1` to both proxy bypass lists while preserving existing entries. Reopen the terminal and inspect Proxy Configuration in `flutter doctor -v`.
{% enden %}

[Apple 平台 / iOS](https://docs.flutter.dev/platform-integration/ios/setup) · [Android](https://docs.flutter.dev/platform-integration/android/setup) · [下一篇 / Next — Dart](/flutter/dart/)
