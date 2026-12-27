# 环境搭建

## 安装 Flutter SDK

1. 从 [Flutter 官方归档页](https://docs.flutter.dev/release/archive)下载最新 stable 的 Windows zip。
2. 解压到固定目录，如 `C:\flutter`（路径别带中文和空格）。
3. 把 `C:\flutter\bin` 加进系统 PATH。

验证安装：

```bash
flutter --version
```

## 国内镜像（重要）

Flutter 本体和 pub 包默认走境外，下载会卡。设置两个环境变量：

| 变量名                      | 值                                |
| --------------------------- | --------------------------------- |
| `PUB_HOSTED_URL`            | `https://pub.flutter-io.cn`       |
| `FLUTTER_STORAGE_BASE_URL`  | `https://storage.flutter-io.cn`   |

Windows 在「系统属性 → 环境变量」里加，加完**重启终端**才生效。

## flutter doctor

`flutter doctor` 检查环境缺什么，输出清单里每一项：

```bash
flutter doctor
```

- 有 `×` 就按提示修。常见问题：
  - 没装 Android Studio → 装它（主要是要它的 Android SDK）。
  - 没接受 Android license → `flutter doctor --android-licenses` 一路 y。
  - 某项看不清原因 → `flutter doctor -v` 看详情。

不需要的部分（如 Visual Studio 的桌面支持）可以先不管，`×` 不影响 Android/Web 开发。

## 编辑器

- **VS Code**：装 `Flutter` 和 `Dart` 两个插件。
- **Android Studio**：`File → Settings → Plugins` 搜 Flutter 安装。

## 跑起第一个应用

```bash
flutter create my_app    # 创建项目
cd my_app
flutter run              # 运行，会列出可用设备让你选
```

运行时快捷键：

| 按键 | 效果                       |
| ---- | -------------------------- |
| `r`  | 热重载，秒级生效，状态保留 |
| `R`  | 热重启，整个应用重启       |
| `q`  | 退出                       |

IDE 里保存文件自动热重载，不用手动按。

## 常见坑

**1. 卡在下载依赖**：检查镜像环境变量是否生效（重启终端），或 `flutter pub get` 单独重试。

**2. `flutter` 命令找不到**：PATH 没配好，或没重启终端。

**3. 设备列表为空**：Android Studio 里先建一个 AVD 模拟器，或插真机开 USB 调试。

**4. 首次 build 很慢**：Gradle 首次下载依赖是正常现象，之后会快。
