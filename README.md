<div align="center">

# 📖 DictionaryKSP

**A modern Android English Dictionary app built with Jetpack Compose, Material 3, Ktor, and Dagger Hilt using KSP.**

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.0-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Hilt + KSP](https://img.shields.io/badge/Hilt-KSP%202.0.0-FF6F00?style=for-the-badge&logo=android&logoColor=white)](https://dagger.dev/hilt/)
[![Ktor](https://img.shields.io/badge/Ktor%20Client-2.3.8-087CFA?style=for-the-badge&logo=ktor&logoColor=white)](https://ktor.io/)
[![Min SDK](https://img.shields.io/badge/Min%20SDK-24%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

</div>

---

## ✨ Overview

**DictionaryKSP** is a clean, responsive English dictionary application for Android. Powered by the [Free Dictionary API](https://dictionaryapi.dev/), it lets users look up word definitions, phonetic transcriptions, parts of speech, and usage examples through an expressive Material 3 interface with edge-to-edge rendering and adaptive Light & Dark themes.

The project demonstrates a production-ready Android setup migrating annotation processing from KAPT to **Kotlin Symbol Processing (KSP)** alongside **Ktor Client** and **Clean Architecture**.

---

## 📱 App Showcase

> UI illustration rendered directly from [`MainActivity.kt`](app/src/main/java/com/riezki/dictionaryksp/presenter/MainActivity.kt), [`MainScreen.kt`](app/src/main/java/com/riezki/dictionaryksp/presenter/component/MainScreen.kt), [`Meaning.kt`](app/src/main/java/com/riezki/dictionaryksp/presenter/component/Meaning.kt), and [`Theme.kt`](app/src/main/java/com/riezki/dictionaryksp/presenter/ui/theme/Theme.kt).

<div align="center">
  <img src="docs/images/app-showcase.png" alt="DictionaryKSP Light and Dark Mode UI Showcase" width="100%" />
</div>

---

## 🚀 Key Features

- **Instant Word Lookup** — Search any English word via `OutlinedTextField` and inspect its phonetic transcription, meanings, definitions, and real-world examples.
- **Material 3 & Dynamic Color** — Supports Light Mode, Dark Mode, and Android 12+ Material You dynamic theming with edge-to-edge system bar styling.
- **Expressive Compose UI** — Features a `50dp` top-rounded results sheet, horizontal gradient part-of-speech pills (`noun`, `verb`, `adjective`, etc.), and smooth `LazyColumn` scrolling.
- **KSP-Powered Dependency Injection** — Uses Dagger Hilt (`2.51.1`) compiled with KSP (`2.0.0-1.0.24`) for faster build times.
- **Ktor Networking & Kotlinx Serialization** — Type-safe HTTP requests over OkHttp engine with `ContentNegotiation` and structured logging.
- **Reactive State Management** — Unidirectional Data Flow (UDF) driven by `StateFlow<MainState>`, sealed `MainUiEvent`, and `Resource` wrappers.

---

## 🏗️ Architecture

DictionaryKSP follows **Clean Architecture** separated into `data`, `domain`, and `presenter` layers, paired with an **MVI / UDF** presentation pattern:

```mermaid
flowchart LR
    UI["Compose UI\n(MainActivity / MainScreen)"] -->|MainUiEvent| VM["MainViewModel"]
    VM -->|StateFlow&lt;MainState&gt;| UI
    VM -->|getWord| RepoInterface["DictionaryRepository\n(Domain)"]
    RepoImpl["DictionaryRepositoryImpl\n(Data)"] -.->|implements| RepoInterface
    RepoImpl -->|DTO -> Domain| Mapper["Mapper"]
    RepoImpl -->|HTTP GET| Ktor["KtorApi\n(OkHttp + Serialization)"]
    Ktor -->|HTTPS| API["api.dictionaryapi.dev"]
```

### Layer Breakdown

| Layer | Responsibility | Key Components |
| :--- | :--- | :--- |
| **`presenter`** | Jetpack Compose UI, state, events, and theme | [`MainActivity`](app/src/main/java/com/riezki/dictionaryksp/presenter/MainActivity.kt), [`MainViewModel`](app/src/main/java/com/riezki/dictionaryksp/presenter/MainViewModel.kt), [`MainScreen`](app/src/main/java/com/riezki/dictionaryksp/presenter/component/MainScreen.kt), [`Meaning`](app/src/main/java/com/riezki/dictionaryksp/presenter/component/Meaning.kt) |
| **`domain`** | Pure Kotlin business models & repository contract | [`WordItem`](app/src/main/java/com/riezki/dictionaryksp/domain/model/WordItem.kt), [`Meaning`](app/src/main/java/com/riezki/dictionaryksp/domain/model/Meaning.kt), [`Definition`](app/src/main/java/com/riezki/dictionaryksp/domain/model/Definition.kt), [`DictionaryRepository`](app/src/main/java/com/riezki/dictionaryksp/domain/repository/DictionaryRepository.kt) |
| **`data`** | Remote API client, DTOs, mappers, and repository impl | [`KtorApi`](app/src/main/java/com/riezki/dictionaryksp/data/remote/api/KtorApi.kt), [`DictionaryRepositoryImpl`](app/src/main/java/com/riezki/dictionaryksp/data/repository/DictionaryRepositoryImpl.kt), [`Mapper`](app/src/main/java/com/riezki/dictionaryksp/data/mapper/Mapper.kt) |
| **`di`** | Hilt singleton & repository bindings | [`AppModule`](app/src/main/java/com/riezki/dictionaryksp/di/AppModule.kt), [`RepositoryModule`](app/src/main/java/com/riezki/dictionaryksp/di/RepositoryModule.kt) |

---

## 🛠️ Tech Stack & Libraries

| Category | Technology | Version |
| :--- | :--- | :--- |
| **Language** | Kotlin | `2.0.0` |
| **UI Toolkit** | Jetpack Compose (BOM) + Material 3 | `2024.10.00` |
| **Dependency Injection** | Dagger Hilt + KSP | `2.51.1` / `2.0.0-1.0.24` |
| **Networking** | Ktor Client (`core`, `okhttp`, `cio`, `android`, `logging`) | `2.3.8` |
| **Serialization** | Kotlinx Serialization JSON | `1.7.1` |
| **Async / Concurrency** | Kotlinx Coroutines & `StateFlow` | `1.9.0` |
| **System UI** | Accompanist System UI Controller | `0.27.0` |
| **Build System** | Gradle Version Catalog (`libs.versions.toml`) + AGP | `8.7.0` |

---

## 📂 Project Structure

```text
DictionaryKSP/
├── app/src/main/java/com/riezki/dictionaryksp/
│   ├── data/
│   │   ├── mapper/                  # DTO to Domain model mappers
│   │   ├── remote/
│   │   │   ├── api/                 # KtorApi endpoint & base URL
│   │   │   └── model/               # Serializable DTO classes
│   │   └── repository/              # DictionaryRepositoryImpl
│   ├── di/                          # Hilt modules (AppModule, RepositoryModule)
│   ├── domain/
│   │   ├── model/                   # WordItem, Meaning, Definition
│   │   └── repository/              # DictionaryRepository interface
│   ├── presenter/
│   │   ├── component/               # MainScreen, WordResult, Meaning
│   │   ├── event/                   # MainUiEvent sealed interface
│   │   ├── state/                   # MainState data class
│   │   ├── ui/theme/                # Color, Type, DictionaryKSPTheme
│   │   ├── MainActivity.kt
│   │   └── MainViewModel.kt
│   ├── utils/                       # Resource wrapper (Loading, Success, Failure)
│   └── MyApp.kt                     # @HiltAndroidApp entry point
├── docs/images/
│   └── app-showcase.png             # Light & Dark mode UI illustration
└── gradle/
    └── libs.versions.toml           # Centralized dependency versions
```

---

## ⚙️ Getting Started

### Prerequisites

- **Android Studio** Ladybug (or newer)
- **JDK 17**
- **Android SDK 34** (Min SDK 24)

### Build & Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/IkkyKun10/DictionaryKSP.git
   cd DictionaryKSP
   ```

2. **Open in Android Studio** or build via Gradle wrapper:
   ```bash
   ./gradlew assembleDebug
   ```

3. **Run on an emulator or physical device** (requires internet connection to query `api.dictionaryapi.dev`).

---

## 👤 Author

**Riezky Maisyar** ([@IkkyKun10](https://github.com/IkkyKun10))

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and learn from it.
