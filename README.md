<p align="center"><img src="docs/images/banner.png" alt="Scouter App 2023, an Android robotics scouting app with QR reports"></p>

Scouter App 2023 helps robotics scouts record robot performance during matches and hand off reports by QR code.

![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=flat&logo=android-studio&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![XML](https://img.shields.io/badge/XML-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

## Highlights

- **3 match phases** cover autonomous, teleoperated play, and endgame, including docking and parking outcomes.
- **27 scoring positions per grid** let scouts mark where cones and cubes were placed during autonomous and teleoperated play.
- **30 fields in each QR report** carry match details, scoring grids, endgame outcomes, and scout notes.

## In-app artwork

| Scoring field | Cube control | Cone control |
| --- | --- | --- |
| <img src="app/src/main/res/drawable/gray_field.png" alt="Grayscale scoring field with three raised platforms" width="420"> | <img src="app/src/main/res/drawable/xcube.png" alt="Purple cube with a red X" width="100"> | <img src="app/src/main/res/drawable/xtraingle.png" alt="Yellow cone with a red X" width="100"> |

## How it works

1. Enter the match number, team number, alliance, and driver station.
2. Record scoring by grid position, track game-piece pickups and endgame outcomes, and add notes.
3. Confirm the match details and display a QR code for an external scanner.

## Run it

Clone the repo and open its root folder in Android Studio.

```bash
git clone https://github.com/Gitmaster511/Scouter-App-2023
cd Scouter-App-2023
```

Install Android SDK 33, select an emulator or device on API 21 or later, and run the `app` configuration. For a command-line debug build, set Gradle to use JDK 11 and run the included wrapper.

```bash
sh gradlew :app:assembleDebug
```

## Stack

- **Android UI** written in Java with XML layouts, AndroidX AppCompat, and Material Components.
- **QR generation** via ZXing. The project uses Android Gradle Plugin 7.4.1 and Gradle 7.5.

## Notes

- The forms are specific to the 2023 game. The app passes each report between screens and displays it as a QR code for an external scanner.
- The checked-in IDE settings reference a Nexus 7 (2012) emulator. The build declares API 21 as its minimum.
- The two example tests check arithmetic and the app package name.

## License

[MIT](LICENSE)
