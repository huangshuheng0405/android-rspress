# Android Studio

工欲善其事。这里记的是两个最影响日常手感的设置：**代码补全忽略大小写**和**保存时自动格式化**。配一次，后面每写一行代码都受益。

## 先打开设置

| 系统            | 入口                           | 快捷键           |
| --------------- | ------------------------------ | ---------------- |
| Windows / Linux | `File → Settings`              | `Ctrl + Alt + S` |
| macOS           | `Android Studio → Settings...` | `Cmd + ,`        |

设置窗口左上角有个**搜索框**，找不到某一项时直接搜关键字最快，比一层层点目录快得多。下面每节都给了搜索词。

## 一、代码补全忽略大小写

### 问题是什么

默认情况下，补全是**区分大小写**的。你输入 `textview`，它补不出 `TextView`；输入 `recyclerview`，补不出 `RecyclerView`。而 Android 里的类名基本都是大驼峰，等于每敲一个类都要按 Shift 切大写，很难受。

### 步骤

1. 打开 `Settings`
2. 左边依次展开 **`Editor` → `General` → `Code Completion`**
3. 找到 **`Match case`**，**取消勾选**

搜索词：`Match case`

```
Settings
└── Editor
    └── General
        └── Code Completion
            ├── [ ] Match case        ← 取消勾选这一项
            ├── [x] Show suggestions as you type
            └── ...
```

4. 点右下角 **`Apply`**，再点 **`OK`**

### 旧版本不一样

Android Studio 2021 及更早的版本，这一项不是勾选框，而是下拉菜单：

- `Editor → General → Code Completion`
- 找到 **`Case sensitive completion`**
- 下拉选 **`None`**

`None` 就是完全不区分大小写；`First letter` 只匹配首字母大小写；`All` 是严格匹配。

### 验证

在任意 Kotlin 文件里输入小写的 `textview`，按补全键（或用方向键选）：

- 配好了：`TextView` 出现在候选列表里
- 没配好：列表里什么都有，就是没有 `TextView`

## 二、保存时自动格式化

### 步骤

1. 打开 `Settings`
2. 左侧点 **`Tools` → `Actions on Save`**
3. 勾选这三项：

| 选项               | 作用                           | 建议                           |
| ------------------ | ------------------------------ | ------------------------------ |
| `Reformat code`    | 按代码风格重排缩进、空格、换行 | **必勾**                       |
| `Optimize imports` | 删掉没用到的 import            | 建议勾                         |
| `Rearrange code`   | 按规则重排成员顺序             | **别勾**，会把你的代码结构打乱 |

搜索词：`Actions on Save`

4. 点 `Apply` → `OK`

### 验证

随便找个 Kotlin 文件，故意把缩进写乱、多加几个空行，然后按 **`Ctrl + S`**（macOS 是 `Cmd + S`）。

保存后代码应该立刻被整理整齐，没用的 import 也会消失。

### 两个必须知道的注意点

**1. 只在“显式保存”时触发**

`Actions on Save` 挂的是 IDE 的保存动作。**你按 `Ctrl + S` 一定触发**，但切到别的窗口时那种“自动保存”不保证触发（不同版本行为不一致）。

所以习惯上还是：改完代码按一下 `Ctrl + S`，别指望切窗口。

**2. 它也会格式化 Markdown 和 XML**

这个选项对**所有支持格式化的文件类型**生效，包括 `.md`。也就是说你在 IDE 里编辑文档、按 `Ctrl + S`，表格会被重新对齐、列表可能被重排。

如果你不想让文档被 IDE 动，点 **`Configure scope...`**，把 `*.md` 排除掉：

```
Actions on Save → Configure scope...
```

或者在 `Settings → Editor → Code Style → Markdown` 里把格式化选项关掉。

## 三、配套的两个设置

配完上面两项，建议顺手把这两个也调了，一起组成“写完就整齐”的体验。

### 代码风格统一

`Settings → Editor → Code Style → Kotlin`，右上角 **`Set from...`** → 选 **`Kotlin style guide`**（官方风格）。

这样 `Reformat code` 才是按官方规范排的，而不是 IDE 的默认猜测。

### 自动导包

`Settings → Editor → General → Auto Import`：

- Kotlin 区域勾选 `Add unambiguous imports on the fly`
- 勾选 `Optimize imports on the fly`

这样写类名时 import 自动补上，删代码后 import 自动清理，不用等保存。

## 四、常用快捷键

| 操作                   | Windows / Linux  | macOS               |
| ---------------------- | ---------------- | ------------------- |
| 格式化当前文件         | `Ctrl + Alt + L` | `Cmd + Option + L`  |
| 优化 import            | `Ctrl + Alt + O` | `Ctrl + Option + O` |
| 保存（触发上面的动作） | `Ctrl + S`       | `Cmd + S`           |
| 全局搜索               | 双击 `Shift`     | 双击 `Shift`        |
| 查找类                 | `Ctrl + N`       | `Cmd + O`           |
| 查看最近文件           | `Ctrl + E`       | `Cmd + E`           |

## 五、让团队保持一致

`Actions on Save` 是**个人 IDE 设置**，存在本机，不跟着 Git 走。想团队统一，有两个办法：

**1. `.editorconfig`（推荐）**

在项目根目录放一个 `.editorconfig`，缩进、换行、字符集这些会被 IDE 读取：

```ini
root = true

[*]
charset = utf-8
indent_style = space
indent_size = 4
insert_final_newline = true
trim_trailing_whitespace = true

[*.{kt,kts}]
indent_size = 4

[*.md]
trim_trailing_whitespace = false
```

注意 `[*.md]` 那段：Markdown 里行尾两个空格表示换行，自动去掉会破坏排版。

**2. 导出设置**

`File → Manage IDE Settings → Export Settings`，把配置导成 zip 给同事导入。适合小团队一次性对齐。

## 常见问题

| 现象                   | 原因                                                                           |
| ---------------------- | ------------------------------------------------------------------------------ |
| 保存了但没格式化       | 用的是切窗口的自动保存，不是 `Ctrl + S`；或者 `Reformat code` 没勾上           |
| 补全还是要打大写       | `Match case` 没取消，或者改完没点 `Apply`                                      |
| 格式化后代码更难看了   | `Rearrange code` 被勾上了，取消它                                              |
| 文档表格被重排了       | `Actions on Save` 对 Markdown 也生效，用 `Configure scope` 排除 `*.md`         |
| 同事的代码格式和我不同 | 各自的 IDE 设置不同，用 `.editorconfig` + `Set from → Kotlin style guide` 对齐 |
| 改完设置没生效         | 需要重启的话 IDE 会提示；大多数设置点 `Apply` 即时生效                         |
