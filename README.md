# YouFit (HealthTracker)

Welcome to **YouFit** (also known as HealthTracker)! This is an Android application designed to help users track their health and fitness goals. 

## 🚀 Overview

The project is built using modern Android development practices and is divided into several modules to ensure a clean architecture:

- **`app`**: The main Android application module containing the UI and presentation layer.
- **`domain`**: Contains the core business logic and use cases.
- **`data`**: Handles data operations, repositories, and data sources (local/remote).
- **`ml`**: Integrates Machine Learning models for advanced fitness tracking and analytics.

## 🛠 Tech Stack
- **Language**: Kotlin
- **Build System**: Gradle (Kotlin DSL)
- **Architecture**: Clean Architecture (App, Domain, Data, ML layers)

## 🏃‍♂️ Getting Started

### Prerequisites
- [Android Studio](https://developer.android.com/studio) (latest version recommended)
- JDK 17 or higher

### Building and Running
1. Clone this repository to your local machine.
2. Open the project in Android Studio.
3. Allow Gradle to sync and download all necessary dependencies.
4. Run the app on an emulator or a physical Android device.

Alternatively, you can build the project from the command line:
```bash
./gradlew build
```

## 🧪 Testing
To run tests across all modules:
```bash
./gradlew test
```

## 📄 License
This project is for personal use and learning purposes. Feel free to explore the code!