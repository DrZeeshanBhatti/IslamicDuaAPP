# IslamicDuaAPP

Developed by Dr. Zeeshan Bhatti

## Overview
`IslamicDuaAPP` (package: `com.drzeeshan.islamicduaapp`) is an Android Studio Java project scaffolded using the **Navigation Drawer Views Activity** template with `ViewBinding`, `ViewModel`, `LiveData`, and AndroidX Navigation.

## Learning Objectives
- Organizing a Navigation Drawer app with `DrawerLayout`, `NavigationView`, and `NavController`.
- Connecting fragments (`HomeFragment`, `GalleryFragment`, `SlideshowFragment`) to `ViewModel` and `LiveData`.
- Using **View Binding** (`FragmentHomeBinding`, `FragmentGalleryBinding`, `FragmentSlideshowBinding`) safely with `onDestroyView()` cleanup.

## Technologies Used
- **Language:** Java (Java 11)
- **UI & Layouts:** XML, `DrawerLayout`, `NavigationView`, View Binding
- **AndroidX Libraries:** `appcompat`, `constraintlayout`, `lifecycle` (`ViewModel`, `LiveData`), `navigation-fragment`, `navigation-ui`
- **Design:** Material Components (`com.google.android.material:material`)
- **Build System:** Gradle 8.13 (Kotlin DSL) with Android Gradle Plugin 8.11.2
- **Testing Dependencies:** JUnit 4, AndroidX JUnit, Espresso

## Project Features
- **Template Navigation Drawer Structure:** Three scaffolded destinations (`HomeFragment`, `GalleryFragment`, `SlideshowFragment`) each paired with a `ViewModel` exposing `LiveData<String>`.
- Note: Custom Islamic Dua content has not been added yet; fragments currently display template placeholder text (`"This is home fragment"`, `"This is gallery fragment"`, `"This is slideshow fragment"`).

## Project Structure
```text
IslamicDuaAPP/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/drzeeshan/islamicduaapp/
│       │   ├── MainActivity.java
│       │   └── ui/
│       │       ├── home/
│       │       ├── gallery/
│       │       └── slideshow/
│       └── res/layout/
│           ├── activity_main.xml
│           ├── app_bar_main.xml
│           ├── content_main.xml
│           ├── nav_header_main.xml
│           ├── fragment_home.xml
│           ├── fragment_gallery.xml
│           └── fragment_slideshow.xml
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
└── gradlew.bat
```

## Requirements
- **Android Studio:** Compatible with AGP 8.11.2 (exact version Not specified in project files)
- **JDK:** Java 11
- **Gradle:** 8.13 (configured via Gradle Wrapper)
- **Android SDK:** `minSdk 24`, `compileSdk 36`, `targetSdk 36`

## How to Run
1. Clone or download this repository.
2. Open **Android Studio** and select **Open**.
3. Choose the `IslamicDuaAPP` folder.
4. Wait for Gradle Sync to finish and run on an emulator or device (API 24+).

## Educational Purpose
This project is an educational example demonstrating Android Studio's Navigation Drawer architecture with ViewModel, LiveData, and View Binding.

## Author
Dr. Zeeshan Bhatti

GitHub:
https://github.com/DrZeeshanBhatti
