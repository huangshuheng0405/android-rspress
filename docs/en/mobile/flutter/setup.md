# Setup

## Install the Flutter SDK

1. Download the latest stable Windows zip from the [Flutter official archive](https://docs.flutter.dev/release/archive).
2. Extract it to a fixed directory such as `C:\flutter` (avoid Chinese characters and spaces in the path).
3. Add `C:\flutter\bin` to the system PATH.

Verify the installation:

```bash
flutter --version
```

## China mirrors (important)

Flutter itself and pub packages default to overseas servers, so downloads can stall. Set two environment variables:

| Variable name              | Value                             |
| -------------------------- | --------------------------------- |
| `PUB_HOSTED_URL`           | `https://pub.flutter-io.cn`       |
| `FLUTTER_STORAGE_BASE_URL` | `https://storage.flutter-io.cn`   |

On Windows, add them under "System Properties → Environment Variables"; they only take effect after **restarting the terminal**.

## flutter doctor

`flutter doctor` checks what is missing from your environment and prints a checklist:

```bash
flutter doctor
```

- If you see `×`, fix it following the hint. Common issues:
  - Android Studio not installed → install it (mainly for its Android SDK).
  - Android licenses not accepted → run `flutter doctor --android-licenses` and press y all the way.
  - An item with an unclear reason → run `flutter doctor -v` for details.

Parts you do not need (such as Visual Studio desktop support) can be ignored; `×` does not affect Android/Web development.

## Editor

- **VS Code**: install the `Flutter` and `Dart` extensions.
- **Android Studio**: `File → Settings → Plugins`, search for Flutter and install it.

## Run your first app

```bash
flutter create my_app    # create a project
cd my_app
flutter run              # run it; available devices will be listed for you to choose
```

Runtime shortcuts:

| Key  | Effect                                              |
| ---- | --------------------------------------------------- |
| `r`  | Hot reload, takes effect in seconds, state preserved |
| `R`  | Hot restart, restarts the whole app                 |
| `q`  | Quit                                                |

In an IDE, saving a file triggers hot reload automatically; no need to press keys manually.

## Common pitfalls

**1. Stuck downloading dependencies**: check whether the mirror environment variables took effect (restart the terminal), or retry with `flutter pub get` separately.

**2. `flutter` command not found**: PATH is not configured properly, or the terminal was not restarted.

**3. Empty device list**: create an AVD emulator in Android Studio first, or plug in a physical device with USB debugging enabled.

**4. First build is very slow**: Gradle downloading dependencies for the first time is normal; later builds will be fast.
