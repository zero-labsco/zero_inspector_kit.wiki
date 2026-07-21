# Installation / 安装

## From pub.dev (Recommended) / 从 pub.dev 安装（推荐）

Add the following to your `pubspec.yaml`:

在 `pubspec.yaml` 中添加以下依赖：

```yaml
dependencies:
  zero_inspector_kit: ^1.0.6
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
      ref: main
```

## Platform Setup / 平台配置

### Android

No additional configuration needed.

无需额外配置。

### iOS

No additional configuration needed.

无需额外配置。

### Desktop (Linux / macOS / Windows)

Desktop platforms use `sqflite_common_ffi` for database operations. Add the following to your `main()` function before `runApp`:

桌面平台使用 `sqflite_common_ffi` 进行数据库操作。在 `main()` 函数的 `runApp` 之前添加以下代码：

```dart
import 'package:sqflite_common_ffi/sqflite_ffi.dart';

void main() {
  // Initialize FFI for desktop database support
  // 为桌面平台初始化 FFI 数据库支持
  sqfliteFfiInit();
  databaseFactory = databaseFactoryFfi;

  ZeroInspectorKit.runAppWithInspector(const MyApp());
}
```

## Import / 导入

```dart
import 'package:zero_inspector_kit/zero_inspector_kit.dart';
```

## Requirements / 环境要求

| Requirement | Version |
|-------------|---------|
| Flutter | >= 3.3.0 |
| Dart SDK | >= 3.11.0 < 4.0.0 |

## Next Steps / 下一步

- [Getting Started](Getting-Started) — Quick start guide / 快速开始
- [Usage](Usage) — Full usage guide / 完整使用指南
