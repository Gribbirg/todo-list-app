# ToDoApp architecture

## Startup and navigation

[TodoApplication](../app/src/main/java/ru/gribbirg/todoapp/TodoApplication.kt) creates the Dagger application component, injects a worker factory and registers a callback for Wi-Fi and cellular connectivity. It schedules unique periodic work with an eight-hour interval. Both the worker and the network callback live in [core/data/background](../core/data/src/main/java/ru/gribbirg/data/background) and request a list refresh.

[MainActivity](../app/src/main/java/ru/gribbirg/todoapp/MainActivity.kt) hosts Compose. The [navigation graph](../app/src/main/java/ru/gribbirg/todoapp/navigation/NavGraph.kt) starts on the task list and connects the list, editor, settings and about screens. Each screen lives under its own module in [feature](../feature). Shared components and styling live in `core/ui` and `core/theme`.

## Task storage and synchronization

[domain](../domain/src/main/java/ru/gribbirg/domain) defines the task model, repository contracts and merge interface. Feature ViewModels use these contracts. [TodoItemRepositoryImpl](../core/data/src/main/java/ru/gribbirg/data/TodoItemRepositoryImpl.kt) coordinates Room in `core/db` and the Ktor client in `core/network`.

1. Requesting the task flow starts a refresh and returns a stream of local rows mapped to domain objects. A separate flow exposes network state.
2. Adds, edits and deletions write to Room first. The repository skips remote requests when signed out. A network failure leaves the local change in place.
3. For a signed-in refresh, the repository saves the previous sync time before fetching the remote list. It reads local rows and passes both lists and that timestamp to the [merger](../core/utils/src/main/java/ru/gribbirg/utils/ItemsListsMergerImpl.kt).
4. The merger matches tasks by ID. The later edit wins, with local edits winning ties. A task found on only one side survives if its edit time is **at or after** the previous sync time. This prevents older deleted tasks from reappearing.
5. The repository replaces the local list and sends the merged list to the server. These writes are separate. A wrong revision triggers a refresh and retries the request. This path currently has no retry limit, including during a nested refresh.

## Accounts and build configuration

The settings feature passes a successful Yandex Login SDK token to [LoginRepositoryImpl](../core/data/src/main/java/ru/gribbirg/data/LoginRepositoryImpl.kt). The repository uses the DataStore-backed key-value interface. Signing out clears the stored token, revision and last update time.

[Build conventions](../build-logic/src/main/kotlin) configure Android modules, signing and the Yandex manifest placeholder. The [app build script](../app/build.gradle.kts) configures the Telegram APK reporter. These build settings come from the root `secrets.properties` described in the [setup instructions](../README.md#build-and-run).

## Verification

Run the [unit tests and offline check](../README.md#build-and-run). For synchronization changes, inspect `ListMergerImplTest` in `core/utils`, `TodoItemRepositoryImplTest` in `core/data` and `ItemsApiClientImplTest` in `core/network`. Cover equal timestamps, one-sided deletions and failed requests when changing merge or retry behavior.

Record architectural choices and trade-offs in the [decision log](decisions/README.md).
