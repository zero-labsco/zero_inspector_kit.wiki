# Installation / 安装

## From pub.dev (Recommended) / 从 pub.dev 安装（推荐）

Add the following to your `pubspec.yaml`:

在 `pubspec.yaml` 中添加以下依赖：

```yaml
dependencies:
  zero_inspector_kit: ^1.4.2
```

Then run:

然后运行：

```bash
flutter pub get
```

## From GitHub / 从 GitHub 安装

Alternatively, install from GitHub:

或者从 GitHub 安装：

```yaml
dependencies:
  zero_inspector_kit:
    git:
      url: https://github.com/zero-labsco/zero_inspector_kit.git
      ref: release/v1.4.2
```

## Platform Setup / 平台配置

### Android

No additional configuration needed.

无需额外配置。

### iOS

No additional configuration needed.

无需额外配置。

## Import / 导入

```dart
import 'package:zero_inspector_kit/zero_inspector_kit.dart';
```

## Requirements / 环境要求

| Requirement | Version |
|-------------|---------|
| Flutter | >= 3.3.0 |
| Dart SDK | >= 3.11.0 < 4.0.0 |

## Quick Try (no version needed) / 免版本号快速体验

Want to try it without adding a dependency? Just clone the repo and run the bundled demo:

想先体验、不想手动加依赖？直接克隆仓库运行自带的 demo 即可：

```bash
git clone https://github.com/zero-labsco/zero_inspector_kit.git
cd zero_inspector_kit/example
flutter pub get
flutter run
```

The `example/` app references the package via a local `path:` dependency, so it always tracks the latest code — no version number to manage.

`example/` 通过本地 `path:` 依赖引用本插件，始终跟随最新代码，无需管理任何版本号。

## Next Steps / 下一步

- [Getting Started](Getting-Started) — Quick start guide / 快速开始
- [Usage](Usage) — Full usage guide / 完整使用指南
