# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Ground Rules

**Always verify against actual code — never trust documentation alone.** README files, comments, and other docs can be outdated or wrong. Before stating something as fact (e.g. a config value is required, a pattern is used, a convention exists), confirm it by reading the relevant source files, build configs, or tests directly.

## Setup

AWS Amplify (Cognito) is used for auth — the Amplify configuration must be present for sign-in/sign-up flows to work.

## Commands

```bash
# Build
./gradlew build

# Run unit tests (all)
./gradlew testDebugUnitTest

# Run a single test class
./gradlew testDebugUnitTest --tests "com.example.news.presentation.home.HomeViewModelTest"

# Run a single test method
./gradlew testDebugUnitTest --tests "com.example.news.presentation.home.HomeViewModelTest.methodName"

# Install on device/emulator
./gradlew installDebug
```

## Architecture

The app uses **Clean Architecture + MVVM** with three distinct package layers:

- `data/` — Retrofit DTOs, Room entities, DAOs, repository implementations, and mappers
- `domain/` — Pure Kotlin models, repository interfaces, and use cases
- `presentation/` — ViewModels, UI state data classes, and screen event interfaces
- `ui/` — Jetpack Compose screens and composables, plus a `ui/model/` layer with display-ready `ArticleUiModel`

### Data Flow (SSOT)

All reads come from Room via Paging 3. Network fetches write to Room, which then invalidates the PagingSource. This means `refreshArticles()` writes to Room, and Room notifies the UI — **never bypass Room to serve data directly from the network**.

Bookmark state is tracked in an in-memory `_bookmarkedIds: MutableStateFlow<Set<String>>` inside `NewsRepositoryImpl` to avoid expensive JOIN queries on every page. After any bookmark mutation, `refreshBookmarkedIds()` reconciles this cache with Room. Bookmarks are also synced to an AWS backend via `BookmarkApiService`.

### Navigation

`NewsNavigation.kt` defines all routes as a `sealed class Screen`. Three bottom-nav tabs: `Feed`, `Bookmarks`, `Settings`. Full-screen destinations (`ArticleDetail`, `SignInFlow`) hide the bottom bar. The `SignInFlow` passes a `pendingBookmarkId` query param so that a bookmark action interrupted by an auth wall is retried after sign-in (via `savedStateHandle`).

### Auth Flow

`AuthNavigation` is a nested nav graph launched from `SignInFlow`. `AuthViewModel` handles sign-up, confirm, sign-in, and sign-out using AWS Amplify Cognito. `CognitoAuthInterceptor` attaches the Cognito JWT to outgoing `BookmarkApiService` requests.

### ViewModel / Events Pattern

Each screen has:
- A `*UiState` data class (or `StateFlow`) held in the ViewModel
- A `*ScreenEvents` interface defining UI → ViewModel interactions
- ViewModels implement the events interface directly

### Testing Conventions

Tests use JUnit 4, MockK for mocking, Turbine for Flow assertions, and a `MainDispatcherRule` (in `test/util/`) that replaces `Dispatchers.Main` with `UnconfinedTestDispatcher`. All ViewModel tests follow the backtick sentence naming convention: `` `given <condition>, when <action>, then <result>` ``.

### Dependency Injection

Hilt modules live in `di/`:
- `NetworkModule` — Retrofit, OkHttp, API services
- `DatabaseModule` — Room database and DAOs
- `RepositoryModule` — Binds repository interfaces to implementations
