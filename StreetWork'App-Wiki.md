# StreetWork'App Wiki 📚

Welcome to the official wiki for **StreetWork'App**! This guide serves as a comprehensive manual to help you navigate and use the app effectively. 

---

## Table of Contents  
1. [**Overview** 🌟](https://github.com/SwEnt-Group8/Street-work-app/wiki/StreetWork'App-Wiki#overview-)  
2. [**Getting Started** 🚀](https://github.com/SwEnt-Group8/Street-work-app/wiki/StreetWork'App-Wiki##getting-started-)  
3. [**Installation** 📲](https://github.com/SwEnt-Group8/Street-work-app/wiki/StreetWork'App-Wiki##installation-)  
4. [**Versioning** 🔢](https://github.com/SwEnt-Group8/Street-work-app/wiki/StreetWork'App-Wiki##versioning-)  
5. [**Branch Naming Rules** 🌐](https://github.com/SwEnt-Group8/Street-work-app/wiki/StreetWork'App-Wiki##branch-naming-rules-)  
6. [**Commit Guidelines** 🛠️](https://github.com/SwEnt-Group8/Street-work-app/wiki/StreetWork'App-Wiki##commit-guidelines-)  

---

## Overview 🌟  
**StreetWork'App** is an Android application designed to connect street workout enthusiasts and foster real-life interactions within the community. It uses advanced device features such as cameras, proximity sensors, and Bluetooth localization to recommend parks and other workout spots.  

**Key Features**:  
- Find parks and workout-friendly locations.  
- Connect with nearby workout enthusiasts.  
- Propose real-life challenges and activities.  

**Requirements**:  
- Android 12 (SDK 31) or newer (Codename: Snow Cone).  
- APK installation of the latest version.  

---

## Getting Started 🚀  
Before diving into **StreetWork'App**, ensure the following:  
1. **Android Device**: Your phone must be running Android 12 (or later).  
2. **Internet Connection**: Some features may require an internet connection, especially during setup.  

The app supports offline interaction once the initial setup is complete, allowing you to enjoy community-driven workouts anytime!  

---

## Installation 📲  
Follow these steps to install **StreetWork'App**:  

1. **Enable Unknown Sources**:  
   - Go to your phone settings, and allow installations from unknown sources.  

2. **Download the APK**:  
   - Go to the [Releases Page](https://github.com/SwEnt-Group8/Street-work-app/releases) of **StreetWork'App** on GitHub.  
   - Download the latest APK file (e.g., `app-release.apk` on the latest version).  

3. **Install the APK**:  
   - Open the downloaded APK file.  
   - Follow the on-screen instructions to complete the installation.  

4. **Launch and Explore**:  
   - Open the app and start connecting with the street workout community!  

---

## Branch Naming Rules 🌐  
To contribute to the **StreetWork'App** codebase, adhere to these naming conventions for Git branches:  

1. **Lowercase and hyphen-separated**: Use lowercase and hyphens, e.g., `feature/new-feature`.  
2. **Valid characters**: Only `a-z`, `0-9`, and `-` are allowed.  
3. **No trailing hyphens**: Avoid `-` at the end of names.  
4. **Descriptive**: Keep names concise and meaningful.  

**Prefixes**:  
- `feat/`: For new features (e.g., `feat/add-login`).  
- `bugfix/`: For bug fixes (e.g., `bugfix/crash-on-launch`).  
- `hotfix/`: For critical patches (e.g., `hotfix/security-patch`).  
- `release/`: For releases (e.g., `release/v1.2.0`).  
- `docs/`: For documentation (e.g., `docs/update-readme`).  

---

## Commit Guidelines 🛠️  
**Format**:  
- Start with a prefix (`feat`, `fix`, `docs`, etc.).  
- Use the imperative mood in the subject line (e.g., “Add login screen”).  
- Keep the subject under 50 characters.  

**Prefixes**:  
- `feat`: New feature implementation.  
- `fix`: Bug fixes.  
- `docs`: Documentation updates.  
- `refactor`: Code improvements without feature changes.  
- `style`: Code style updates (e.g., formatting).  
- `test`: Adding/modifying tests.  
- `chore`: Maintenance tasks.  

**Optional**
You can specify the general subject of the commit by putting it in brackets after the prefix. 

**Example**:  
```text
feat(park): Add park recommendation feature

Added the logic for recommending nearby parks using localization.
Improved UI for park suggestions and added test coverage.
```

Enjoy connecting with your community through StreetWork'App! 💪✨