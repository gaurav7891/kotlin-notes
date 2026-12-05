# Kotlin Multiplatform (KMP), KMM & Compose Multiplatform

---

## 1. Introduction for Beginners

When building mobile applications for both **Android** and **iOS**, traditional development required writing two completely separate apps in two different languages:
- **Android App:** Written in Kotlin / Java using Android Studio.
- **iOS App:** Written in Swift / Objective-C using Xcode.

This meant duplicating 100% of the business logic, API calls, database code, and bug fixes.

**Kotlin Multiplatform (KMP)** was created by JetBrains to solve this duplication problem without forcing you to compromise on native performance or native UI capabilities.

---

## 2. Key Terminology: KMP vs KMM vs Compose Multiplatform

It's common to hear these terms mixed up. Here is what each one means:

| Term | What it stands for | What it does |
| :--- | :--- | :--- |
| **KMP** | Kotlin Multiplatform | The overarching technology that allows running Kotlin code on multiple platforms (Android, iOS, Desktop, Web, Server). |
| **KMM** | Kotlin Multiplatform Mobile | An older brand term specifically referring to sharing code between Android and iOS. *(Note: JetBrains now officially uses "KMP" for mobile as well).* |
| **CMP** | Compose Multiplatform | A UI framework based on Jetpack Compose that lets you share **declarative UI code** across Android, iOS, Desktop, and Web. |

---

## 3. How KMP Works (Under the Hood)

Unlike Flutter or React Native, KMP **does not use a webview or JavaScript bridge**. 

Kotlin compiles directly to the native target of each platform:

```
                      ┌──> JVM Bytecode / DEX (Android)
                      │
   Common Kotlin  ────┼──> Native iOS Binary (LLVM / Apple Framework)
    (commonMain)      │
                      ├──> JVM Bytecode (Desktop / Mac / Windows / Linux)
                      │
                      └──> WebAssembly / JavaScript (Web)
```

1. **Android:** Compiles Kotlin to standard JVM bytecode / DEX.
2. **iOS:** Kotlin code is compiled via **Kotlin/Native** directly into native Objective-C/Swift binary framework (`.framework`). Xcode links it just like a native Swift library!
3. **Desktop & Web:** Compiles to JVM bytecode or WebAssembly (Wasm).

---

## 4. KMP vs Alternatives (Flutter & React Native)

| Feature | KMP (Kotlin Multiplatform) | Flutter | React Native |
| :--- | :--- | :--- | :--- |
| **Language** | Kotlin | Dart | JavaScript / TypeScript |
| **Code Sharing** | **Flexible:** Share logic only, OR share UI + logic | Must share 100% UI using Flutter's custom renderer | Shares JS code; relies on native bridge components |
| **iOS UI** | Can use 100% native **SwiftUI** or shared **Compose** | Rendered via Flutter Canvas engine | Rendered via native iOS UI views |
| **Performance** | **100% Native** speed (No bridge/runtime penalty) | High (skia/impeller rendering engine) | Medium (JS bridge overhead) |
| **Adoption** | Low risk (can be integrated incrementally into existing apps) | High risk (requires rewriting full app) | Medium risk |

---

## 5. The `expect` / `actual` Mechanism

Sometimes your shared Kotlin code needs access to platform-specific APIs (like Bluetooth, Battery level, or Camera). 

KMP handles this using the `expect` and `actual` keywords:

### Step 1: Declare the requirement in `commonMain` (`expect`)
```kotlin
// commonMain/kotlin/Platform.kt
expect fun getPlatformName(): String
```

### Step 2: Provide the Android implementation in `androidMain` (`actual`)
```kotlin
// androidMain/kotlin/Platform.kt
actual fun getPlatformName(): String {
    return "Android ${android.os.Build.VERSION.RELEASE}"
}
```

### Step 3: Provide the iOS implementation in `iosMain` (`actual`)
```kotlin
// iosMain/kotlin/Platform.kt
import platform.UIKit.UIDevice

actual fun getPlatformName(): String {
    return "${UIDevice.currentDevice.systemName()} ${UIDevice.currentDevice.systemVersion}"
}
```

---

## 6. Shared Architecture & Popular Libraries

In a modern KMP application, you structure your app cleanly:

```
├── composeApp / shared/
│   ├── commonMain/      <-- 80-90% of your code (ViewModels, UseCases, Repositories, Network)
│   ├── androidMain/     <-- Android specific implementations & AndroidManifest
│   ├── iosMain/         <-- iOS specific implementations
│   └── desktopMain/     <-- Desktop specific implementations
```

### Essential Popular Libraries in KMP:

- **Networking:** [Ktor](https://ktor.io/) *(Replaces Retrofit)*
- **Database:** [SQLDelight](https://cashapp.github.io/sqldelight/) or [Room KMP](https://developer.android.com/kotlin/multiplatform/room) *(Replaces Room)*
- **Serialization:** [kotlinx.serialization](https://github.com/Kotlin/kotlinx.serialization) *(Replaces Gson/Moshi)*
- **Dependency Injection:** [Koin](https://insert-koin.io/) or [Kodein](https://koberon.io/) *(Replaces Dagger/Hilt)*
- **Asynchronous / Streams:** Coroutines & `StateFlow`

---

## 7. Step-by-Step Guide: How to Create a New KMP Project

### Prerequisites:
1. **JDK 17 or higher**.
2. **Android Studio** (latest stable version) with the **Kotlin Multiplatform IDE plugin** installed.
3. **Xcode** (if you want to run and test the iOS app on Mac).

---

### Step 1: Use the Web Wizard (Recommended)
1. Open your browser and go to JetBrains official wizard: **[kmp.jetbrains.com](https://kmp.jetbrains.com)**.
2. Enter your project details:
   - **Project Name:** `MyFirstKmpApp`
   - **Project ID:** `com.example.myfirstkmpapp`
3. Select Targets:
   - ✅ **Android**
   - ✅ **iOS** (Select **Share UI (Compose Multiplatform)** or **Do not share UI (SwiftUI)**)
   - *(Optional)* Desktop / Web
4. Click **Download** and extract the zip archive.

---

### Step 2: Open in Android Studio
1. Open Android Studio -> **File -> Open** -> Select the extracted project folder.
2. Wait for Gradle sync to complete.

---

### Step 3: Understanding Project Directory Structure
Once loaded, switch the project view to **Project**:

```
MyFirstKmpApp/
├── composeApp/                 <-- Main shared application UI module
│   └── src/
│       ├── commonMain/         <-- Write UI (Compose) and logic here!
│       ├── androidMain/        <-- Android activity & application class
│       └── iosMain/            <-- Swift export wrappers
├── iosApp/                     <-- Native Xcode project folder
│   ├── iosApp.xcodeproj
│   └── iosApp/ContentView.swift
├── gradle/
└── build.gradle.kts
```

---

### Step 4: Writing a Shared UI Component (Compose Multiplatform)

In `composeApp/src/commonMain/kotlin/App.kt`:

```kotlin
import androidx.compose.animation.AnimatedVisibility
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.material.Button
import androidx.compose.material.MaterialTheme
import androidx.compose.material.Text
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier

@Composable
fun App() {
    MaterialTheme {
        var showDetails by remember { mutableStateOf(false) }

        Column(
            modifier = Modifier.fillMaxWidth(),
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Button(onClick = { showDetails = !showDetails }) {
                Text("Click Me!")
            }

            AnimatedVisibility(showDetails) {
                Text("Running on: ${getPlatformName()}")
            }
        }
    }
}
```

---

### Step 5: Running the App

#### Running on Android:
1. Select the `composeApp` execution target from the top run configuration dropdown in Android Studio.
2. Select your Android Emulator or physical device.
3. Click **Run ▶️**.

#### Running on iOS:
- **Option A (from Android Studio on Mac):**
  1. Select `iosApp` from the run configurations dropdown.
  2. Pick an iOS Simulator (e.g. `iPhone 15`).
  3. Click **Run ▶️**.
- **Option B (from Xcode):**
  1. Open Xcode -> Open project `iosApp/iosApp.xcodeproj`.
  2. Select target device and press **Cmd + R**.

---

## 8. Handling Resources in Compose Multiplatform

In Compose Multiplatform, images, strings, and fonts are stored in `commonMain/composeResources/`:

```
composeApp/src/commonMain/composeResources/
├── drawable/
│   └── ic_logo.xml (or .png/.svg)
├── values/
│   └── strings.xml
└── font/
    └── custom_font.ttf
```

### Accessing Resources in Code:
```kotlin
import myfirstkmpapp.composeapp.generated.resources.Res
import myfirstkmpapp.composeapp.generated.resources.app_name
import myfirstkmpapp.composeapp.generated.resources.ic_logo
import org.jetbrains.compose.resources.painterResource
import org.jetbrains.compose.resources.stringResource

@Composable
fun Header() {
    Column {
        Image(
            painter = painterResource(Res.drawable.ic_logo),
            contentDescription = null
        )
        Text(text = stringResource(Res.string.app_name))
    }
}
```

---

## 9. Swift Interoperability & SKIE

When Kotlin code is compiled for iOS, it generates an Objective-C / Swift interface. Most Kotlin types translate cleanly to Swift:

| Kotlin Type | Swift Type |
| :--- | :--- |
| `String` | `String` |
| `Int` | `Int32` |
| `Long` | `Int64` |
| `Boolean` | `Bool` |
| `List<T>` | `Array<T>` |
| `Map<K, V>` | `Dictionary<K, V>` |

### Kotlin Coroutines & `StateFlow` in Swift:
By default, consuming Kotlin `StateFlow` or `suspend` functions directly in Swift requires boilerplate callbacks.

**SKIE (Swift Kotlin Interface Enhancer)** is a popular Gradle plugin by Touchlab that seamlessly bridges this gap:
- Converts Kotlin `StateFlow` into Swift `AsyncSequence` / `@Observable`.
- Converts Kotlin `Sealed Classes` into native Swift `enum` with associated values!

---

## 10. Unit Testing in KMP (`commonTest`)

Unit testing business logic in KMP is easy because you write tests once in `commonMain/kotlin/.../commonTest`:

```kotlin
// commonTest/kotlin/CalculatorTest.kt
import kotlin.test.Test
import kotlin.test.assertEquals

class CalculatorTest {

    @Test
    fun testAddition() {
        val result = 2 + 3
        assertEquals(5, result)
    }
}
```

Running `./gradlew check` or clicking the run icon in Android Studio will execute the unit tests against **both JVM (Android) and Kotlin/Native (iOS)** test runners!

---

## 11. Architecture Decision Matrix: Share UI or Share Logic Only?

| Approach | When to Choose |
| :--- | :--- |
| **Share UI + Logic** *(Compose Multiplatform)* | Building a new app from scratch, MVP/Startups, internal tools, consistent cross-platform UI design across Android & iOS. |
| **Share Logic Only** *(Native SwiftUI + Jetpack Compose)* | Existing native iOS/Android apps, apps requiring platform-native UI components (iOS Cupertino styling), or heavy platform-specific UI integration. |

---

## 💡 Summary Cheat Sheet for Fresh Graduates

- **What to share?** Share business logic (ViewModels, Network, Database) in `commonMain`. You can choose to share UI (Compose Multiplatform) or build native UI (SwiftUI).
- **No Bridge / No Performance Hit:** KMP produces actual native binaries for iOS and DEX for Android.
- **Key Mechanism:** Use `expect` in `commonMain` and `actual` in `androidMain`/`iosMain` for platform specific APIs.
- **Resources:** Use `Res.drawable` and `Res.string` in Compose Multiplatform.
- **Swift Integration:** Use **SKIE** plugin to make Kotlin `StateFlow` and `suspend` functions feel native in Swift.
- **Start Project:** Use [kmp.jetbrains.com](https://kmp.jetbrains.com) to quickly generate a ready-to-run template.
