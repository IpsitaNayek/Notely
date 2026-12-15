# Notely

**Notely** is a native Android application built with Kotlin and Jetpack Compose, designed around modern Android development practices. It uses Android Jetpack components, local data persistence, Firebase integration, and dependency injection to provide a maintainable application architecture.

The project explores modern Android development through declarative UI design, reactive data handling, persistent storage, and background task management.

## Overview

Notely is developed using a modern Android technology stack, with an emphasis on:

- Declarative UI development using Jetpack Compose.
- Local database management with Room.
- Dependency management using Dagger Hilt.
- Asynchronous programming with Kotlin Coroutines.
- Persistent application preferences using DataStore.
- Background task execution using WorkManager.
- Firebase integration for authentication.

## Tech Stack

| Technology | Purpose |
|---|---|
| **Kotlin** | Primary programming language |
| **Jetpack Compose** | Declarative UI development |
| **Material 3** | Modern Android UI components |
| **Room Database** | Local data persistence |
| **Firebase Authentication** | User authentication |
| **Dagger Hilt** | Dependency injection |
| **Kotlin Coroutines** | Asynchronous programming |
| **Kotlin Flow** | Reactive data streams |
| **Navigation Compose** | Navigation between screens |
| **DataStore Preferences** | Persistent application settings |
| **WorkManager** | Background task management |
| **Coil** | Image loading |
| **KSP** | Kotlin Symbol Processing |

## Architecture & Implementation

Notely uses Android Jetpack components to organize application functionality and manage dependencies.

Some of the key implementation concepts include:

### 1. Declarative UI with Jetpack Compose
- UI components are built using Kotlin and Jetpack Compose.
- Material 3 provides the foundation for UI components.
- Compose Navigation handles application navigation.
- Lifecycle-aware state collection helps the UI observe application data.

### 2. Local Data Persistence with Room
- Room provides an abstraction over SQLite.
- It enables structured local database operations.
- Room integrates with Kotlin Coroutines and Flow for asynchronous and reactive data handling.

### 3. Dependency Injection with Hilt
- Dagger Hilt manages application dependencies.
- Dependencies can be provided and injected across application components.
- Hilt integration with WorkManager supports dependency injection into background workers.

### 4. Background Processing with WorkManager
- WorkManager is integrated with Hilt.
- A custom WorkerFactory is configured through the application class.
- This provides dependency injection support for background workers.

### 5. Persistent Settings with DataStore
- Preferences DataStore handles persistent application settings.
- The application uses a stored dark-theme preference to determine its appearance.
- The theme can follow the system setting when no explicit preference is available.

### 6. Firebase Integration
- Firebase Authentication is included for authentication-related functionality.
- Firebase dependencies are managed through the Firebase Bill of Materials (BOM).



### Prerequisites

Before running the project, ensure you have:

- Android Studio.
- JDK 17.
- Android SDK.
- Kotlin-compatible Gradle environment.
- A Firebase project configured for the application.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/IpsitaNayek/Notely.git
```

**2. Open the project**

Open the cloned project in Android Studio and allow Gradle to synchronize the dependencies.

**3. Configure Firebase**

- Create a project in the [Firebase Console](https://console.firebase.google.com/).
- Register an Android application using the project's application ID.
- Download the `google-services.json` configuration file.
- Place it inside the `app/` directory.
- Enable the Firebase Authentication providers required by your configuration.

**4. Build and run**

Connect an Android device or start an emulator, then run the application through Android Studio.

Alternatively, build using Gradle:

```bash
# Windows
gradlew.bat assembleDebug

# macOS / Linux
./gradlew assembleDebug
```


## Project Goals

Notely is also a practical exploration of modern native Android development, focusing on:

- Building declarative interfaces.
- Managing application state and lifecycle.
- Integrating local databases.
- Implementing dependency injection.
- Managing asynchronous operations.
- Working with persistent preferences.
- Integrating Firebase services.
- Handling background tasks.
