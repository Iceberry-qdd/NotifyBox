<div align="center">

# NotifyBox

![NotifyBox Banner](docs/Snipaste_2026-11-22_22-07-40.png)

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg?style=flat-square)](LICENSE.md)
[![Version](https://img.shields.io/badge/version-1.0.1-blue.svg?style=flat-square)](app/build.gradle.kts)
[![minSdk](https://img.shields.io/badge/minSdk-26-orange.svg?style=flat-square)](app/build.gradle.kts)
[![targetSdk](https://img.shields.io/badge/targetSdk-37-green.svg?style=flat-square)](app/build.gradle.kts)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.0+-purple.svg?style=flat-square)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-UI-brightgreen.svg?style=flat-square)](https://developer.android.com/jetpack/compose)

A powerful Android notification management and cross-device forwarding tool built with modern Android tech stack.

</div>

---

## 📖 Introduction

**NotifyBox** is an Android application designed for notification management and cross-device forwarding. It efficiently listens to, collects, analyzes, backs up, and forwards system notifications, helping users manage fragmented notifications and avoid missing important updates.

### ✨ Core Features

- 🔔 **Notification Listening & Collection**: Real-time monitoring and categorized management of system notifications.
- 📊 **Statistics & Analytics**: Intuitive dashboard visualizing notification sources and frequency distribution.
- 🔄 **Cross-Device Forwarding**: Fast discovery, secure connection, and real-time notification forwarding between nearby devices via Nearby Connections.
- 💾 **Backup & Export**: Support for local backup, recovery, and export of notification history data.
- 🎨 **Modern UI Design**: Built with Jetpack Compose and Material Design 3 (M3), supporting dynamic color and light/dark theme switching.

---

## 📷 Screenshots

| Home Notification List | Statistics Dashboard |
| :---: | :---: |
| ![Home Notification List](web/public/screenshots/Screenshot_home_en_light.webp) | ![Statistics Dashboard](web/public/screenshots/Screenshot_statistic_en_light.webp) |
| **Notification Log Details** | **Backup & Management** |
| ![Notification Log Details](web/public/screenshots/Screenshot_log_en_light.webp) | ![Backup & Management](web/public/screenshots/Screenshot_backup_en_light.webp) |

---

## 🛠️ Build & Development

### Prerequisites
- **Android Studio**: Arctic Fox / Ladybug or newer
- **JDK**: JDK 17
- **Android SDK**: Compile SDK 37, Min SDK 26

### Build Instructions

1. Clone the repository:
   ```bash
   git clone https://github.com/Iceberry-qdd/NotifyBox.git
   cd NotifyBox
   ```

2. Build Debug APK using Gradle:
   - Windows:
     ```cmd
     gradlew.bat app:assembleDebug
     ```
   - macOS / Linux:
     ```bash
     ./gradlew app:assembleDebug
     ```

3. Run Tests:
   ```bash
   ./gradlew test
   ```

---

## 📄 License

This project is licensed under the [Apache License 2.0](LICENSE.md).

```text
Copyright (C) 2025 Iceberry-qdd

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

     http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
