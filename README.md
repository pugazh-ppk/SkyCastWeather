# SkyCast Weather

![SkyCast Weather banner]<img width="352" height="797" alt="image" src="https://github.com/user-attachments/assets/a4d28750-58a0-43d5-ba77-5b5584e06e7d" />


SkyCast Weather is an Android app for checking the current weather of a city. It is built with Kotlin and XML, and will get its live data from the OpenWeatherMap API.

> **Project status: in development.** The project setup and package structure are in progress. Items marked 🔜 are planned and not built yet.

## Contents

- [About the project](#about-the-project)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Screenshots](#screenshots)
- [Code structure](#code-structure)
- [How the app will work](#how-the-app-will-work)
- [Code explanation](#code-explanation)
- [Getting started](#getting-started)
- [How to use](#how-to-use)
- [Author](#author)

## About the project

**The problem:** Many weather apps are crowded with details, when most people only want a quick answer: how is the weather in my city right now?

**The solution:** SkyCast Weather aims to show that answer on one simple screen. The user types a city name and sees its weather.

**What I am learning from it:** Android layouts in XML, Kotlin, calling a REST API, and organising an app into clear layers.

## Features

| Feature | Status |
|---|---|
| Android project in Kotlin and XML | ✅ Done |
| Custom background and card drawables | ✅ Done |
| Layered package structure | 🚧 In progress |
| Search weather by city name | 🔜 Planned |
| Temperature, condition, humidity and wind speed | 🔜 Planned |
| Loading and error messages | 🔜 Planned |

## Tech stack

| Tool | Used for |
|---|---|
| Kotlin | App programming language |
| XML | Screen layouts and drawables |
| Android Studio | Development and emulator |
| Gradle (Kotlin DSL) | Building the app |
| Retrofit 🔜 | Calling the weather API |
| OpenWeatherMap API 🔜 | Live weather data |

## Screenshots

**Package structure in Android Studio (during development)**

![Package structure in Android Studio]<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0498ce0a-5cc1-49d9-95a8-b4096f66a99c" />


<!-- When the app runs, save its screenshot as docs/images/home.png,
     then delete this comment's first and last lines to show it.
**Home screen**

<img src="docs/images/home.png" alt="SkyCast home screen" width="280">
-->

## Code structure

```
app/src/main/
├── java/com/pycompany/skycastweather/
│   ├── MainActivity.kt        ✅ first screen of the app
│   ├── data/
│   │   ├── model/             🔜 classes that hold weather data
│   │   ├── remote/            🔜 Retrofit setup and API calls
│   │   └── repository/        🔜 gives weather data to the UI
│   ├── ui/                    🔜 ViewModel for the screen
│   └── utils/                 🔜 constants and helper functions
├── res/
│   ├── layout/
│   │   └── activity_main.xml  ✅ design of the main screen
│   └── drawable/
│       ├── bg_weather.xml     ✅ screen background
│       └── bg_card.xml        ✅ weather card background
└── AndroidManifest.xml        ✅ app settings and activities
```

🔜 means the code for that folder is not written yet.

## How the app will work

```mermaid
flowchart LR
    A[User enters a city] --> B[MainActivity]
    B --> C[ViewModel]
    C --> D[Repository]
    D --> E[Retrofit]
    E --> F[OpenWeatherMap API]
    F -. weather data .-> E
    E -.-> D
    D -.-> C
    C -. updates screen .-> B
```

Each layer has one job. The screen only displays data, and the repository only fetches it. This makes the code easier to read, test and change.

## Code explanation

### `MainActivity.kt`

This is the first screen that opens when the app starts.

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContentView(R.layout.activity_main)
        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main)) { v, insets ->
            val systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom)
            insets
        }
    }
}
```

| Code | What it does |
|---|---|
| `AppCompatActivity()` | Base class that helps the screen work across Android versions |
| `onCreate()` | Runs when the screen is created |
| `enableEdgeToEdge()` | Lets the app draw behind the status and navigation bars |
| `setContentView(...)` | Loads the design from `activity_main.xml` |
| `findViewById(R.id.main)` | Finds the main layout, which must have the id `main` |
| `setOnApplyWindowInsetsListener` | Gets the size of the system bars |
| `setPadding(...)` | Adds space so the bars do not cover the content |

### Resource files

- **`activity_main.xml`**: the layout of the main screen.
- **`bg_weather.xml`**: the background drawable for the weather screen.
- **`bg_card.xml`**: the background drawable for the weather card.
- **`AndroidManifest.xml`**: registers the activity and app settings. The Internet permission will be added here for the API.

## Getting started

### You need

- Android Studio
- An Android emulator or a phone with USB debugging turned on
- An Internet connection for the first Gradle sync

### Steps

1. Clone the repository. Replace `YOUR-USERNAME` with the GitHub username:

   ```bash
   git clone https://github.com/YOUR-USERNAME/SkyCastWeather.git
   ```

2. In Android Studio, click **File → Open** and choose the `SkyCastWeather` folder.
3. Wait for the Gradle sync to finish.
4. Select an emulator or phone at the top.
5. Click **Run ▶**.

### API key (needed once the weather feature is added)

1. Create an account at [OpenWeatherMap](https://openweathermap.org/api) and copy your API key.
2. Keep the key in `local.properties`, and make sure that file is listed in `.gitignore`.
3. Never upload the key to GitHub.

## How to use

These steps describe the finished app:

1. Open SkyCast Weather.
2. Type a city name, for example `Chennai`.
3. Tap the search button.
4. See the temperature, condition, humidity and wind speed.

## Author

**Yuvarajeshwari S**
Electronics and Communication Engineering student, Sathyabama
[LinkedIn](https://www.linkedin.com/in/yuvarajeshwari-s)
