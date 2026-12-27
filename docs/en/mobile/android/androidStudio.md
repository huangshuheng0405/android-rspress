# Android Studio

## Case-insensitive code completion

### Steps

1. Open `Settings`.
2. Expand **`Editor` → `General` → `Code Completion`** on the left.
3. Find **`Match case`** and **uncheck** it.

4. Click **`Apply`** at the bottom right, then **`OK`**.

## Auto-format on save

### Steps

1. Open `Settings`.
2. On the left click **`Tools` → `Actions on Save`**.
3. Check these three options:

| Option             | Effect                                          | Recommendation                       |
| ------------------ | ----------------------------------------------- | ------------------------------------ |
| `Reformat code`    | Re-indent, space and wrap according to code style | **Must check**                    |
| `Optimize imports` | Remove unused imports                           | Recommended                          |
| `Rearrange code`   | Reorder members by rules                        | **Don't check**; it scrambles your code structure |

Search term: `Actions on Save`

4. Click `Apply` → `OK`.

## Auto import

`Settings → Editor → General → Auto Import`:

- In the Kotlin section, check `Add unambiguous imports on the fly`
- Check `Optimize imports on the fly`

Now imports are added automatically when you type a class name, and cleaned up automatically after deleting code, without waiting for save.

## Project structure

```
app/src/main/
├── AndroidManifest.xml
└── java/com/example/myapp/
    │
    ├── MyApplication.kt
    ├── MainActivity.kt
    │
    ├── di/                                  # dependency injection (Hilt/Koin modules)
    │   ├── DatabaseModule.kt
    │   ├── NetworkModule.kt
    │   └── RepositoryModule.kt              # bind Repository interface → implementation
    │
    ├── presentation/                        # ═══ presentation layer ═══
    │   ├── theme/                           # Compose theme, colors, typography
    │   ├── navigation/                      # NavHost, route definitions
    │   ├── common/                          # shared UI infrastructure across features
    │   │   ├── component/                   # common components (Loading, ErrorBox)
    │   │   ├── UiState.kt                   # sealed interface UiState<out T>
    │   │   └── UiEvent.kt
    │   └── feature/                         # organized by feature
    │       ├── home/
    │       │   ├── HomeScreen.kt            # Composable screen
    │       │   ├── HomeViewModel.kt
    │       │   ├── HomeUiState.kt           # UI model specific to this screen
    │       │   ├── HomeUiMapper.kt          # Domain Entity → UiState mapping
    │       │   └── components/              # components used only by this screen
    │       ├── detail/
    │       │   ├── DetailScreen.kt
    │       │   ├── DetailViewModel.kt
    │       │   └── DetailUiState.kt
    │       └── profile/
    │           └── ...
    │
    ├── domain/                              # ═══ domain layer (pure Kotlin, no Android deps) ═══
    │   ├── model/                           # Entity: pure business models
    │   │   ├── Item.kt
    │   │   └── Category.kt
    │   ├── repository/                      # interface contracts (interfaces only!)
    │   │   ├── ItemRepository.kt
    │   │   └── CategoryRepository.kt
    │   ├── usecase/                         # one class per business operation
    │   │   ├── GetItemsByCategoryUseCase.kt
    │   │   ├── GetItemDetailUseCase.kt
    │   │   └── ToggleFavoriteUseCase.kt
    │   └── common/                          # shared domain (optional)
    │       └── DomainError.kt
    │
    └── data/                                # ═══ data layer ═══
        ├── repository/                      # Repository interface implementations
        │   ├── ItemRepositoryImpl.kt
        │   └── CategoryRepositoryImpl.kt
        ├── remote/                          # network
        │   ├── api/
        │   │   └── ItemApiService.kt        # Retrofit/Ktor interface
        │   ├── dto/
        │   │   └── ItemDto.kt               # network data model
        │   └── datasource/
        │       └── ItemRemoteDataSource.kt
        ├── local/                           # local storage
        │   ├── dao/
        │   │   └── ItemDao.kt               # Room DAO
        │   ├── entity/
        │   │   └── ItemEntity.kt            # database table entity
        │   └── datasource/
        │       └── ItemLocalDataSource.kt
        └── mapper/                          # model conversion between the three layers
            ├── ItemDtoMapper.kt             # DTO → Entity
            └── ItemEntityMapper.kt          # Entity(DB) → Entity(Domain)
```
