# Android Studio

## 代码补全忽略大小写

### 步骤

1. 打开 `Settings`
2. 左边依次展开 **`Editor` → `General` → `Code Completion`**
3. 找到 **`Match case`**，**取消勾选**

4. 点右下角 **`Apply`**，再点 **`OK`**

## 保存时自动格式化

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

## 自动导包

`Settings → Editor → General → Auto Import`：

- Kotlin 区域勾选 `Add unambiguous imports on the fly`
- 勾选 `Optimize imports on the fly`

这样写类名时 import 自动补上，删代码后 import 自动清理，不用等保存。


## 目录结构

```
app/src/main/
├── AndroidManifest.xml
└── java/com/example/myapp/
    │
    ├── MyApplication.kt
    ├── MainActivity.kt
    │
    ├── di/                                  # 依赖注入（Hilt/Koin 模块）
    │   ├── DatabaseModule.kt
    │   ├── NetworkModule.kt
    │   └── RepositoryModule.kt              # 绑定 Repository 接口 → 实现
    │
    ├── presentation/                        # ═══ 表现层 ═══
    │   ├── theme/                           # Compose 主题、颜色、字体
    │   ├── navigation/                      # NavHost、路由定义
    │   ├── common/                          # 跨 feature 共享的 UI 基建
    │   │   ├── component/                   # 通用组件（Loading、ErrorBox）
    │   │   ├── UiState.kt                   # sealed interface UiState<out T>
    │   │   └── UiEvent.kt
    │   └── feature/                         # 按功能组织
    │       ├── home/
    │       │   ├── HomeScreen.kt            # Composable 页面
    │       │   ├── HomeViewModel.kt
    │       │   ├── HomeUiState.kt           # 该页面专属的 UI 模型
    │       │   ├── HomeUiMapper.kt          # Domain Entity → UiState 映射
    │       │   └── components/              # 仅本页面使用的组件
    │       ├── detail/
    │       │   ├── DetailScreen.kt
    │       │   ├── DetailViewModel.kt
    │       │   └── DetailUiState.kt
    │       └── profile/
    │           └── ...
    │
    ├── domain/                              # ═══ 领域层（纯 Kotlin，无 Android 依赖）═══
    │   ├── model/                           # Entity：纯业务模型
    │   │   ├── Item.kt
    │   │   └── Category.kt
    │   ├── repository/                      # 接口契约（只有接口！）
    │   │   ├── ItemRepository.kt
    │   │   └── CategoryRepository.kt
    │   ├── usecase/                         # 每条业务操作一个类
    │   │   ├── GetItemsByCategoryUseCase.kt
    │   │   ├── GetItemDetailUseCase.kt
    │   │   └── ToggleFavoriteUseCase.kt
    │   └── common/                          # 领域共享（可选）
    │       └── DomainError.kt
    │
    └── data/                                # ═══ 数据层 ═══
        ├── repository/                      # Repository 接口的实现
        │   ├── ItemRepositoryImpl.kt
        │   └── CategoryRepositoryImpl.kt
        ├── remote/                          # 网络
        │   ├── api/
        │   │   └── ItemApiService.kt        # Retrofit/Ktor 接口
        │   ├── dto/
        │   │   └── ItemDto.kt               # 网络数据模型
        │   └── datasource/
        │       └── ItemRemoteDataSource.kt
        ├── local/                           # 本地存储
        │   ├── dao/
        │   │   └── ItemDao.kt               # Room DAO
        │   ├── entity/
        │   │   └── ItemEntity.kt            # 数据库表实体
        │   └── datasource/
        │       └── ItemLocalDataSource.kt
        └── mapper/                          # 模型转换，三层模型互转
            ├── ItemDtoMapper.kt             # DTO → Entity
            └── ItemEntityMapper.kt          # Entity(DB) → Entity(Domain)
```