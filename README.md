# 🌻 Plants vs. Zombies 2 — Java Game Recreation

A Java-based recreation of **Plants vs. Zombies 2**, developed as a team project using the LibGDX framework.

The project recreates the core gameplay experience and several major sections of the original game, including level selection, plant management, zombie waves, mini-games, and different game menus.

## 🎮 Game Overview

Plants vs. Zombies 2 is a tower-defense game where players use different plants to defend their garden against waves of zombies.

This project aims to recreate the game's main mechanics, visual experience, and interactive features while organizing the implementation into modular Java components.

## ✨ Features

- **Main Menu:** Game navigation and access to different sections.
- **Chapter Selection:** Explore different game chapters and environments.
- **Level Selection:** Navigate through available levels.
- **Gameplay:** Plant-based defense against incoming zombie waves.
- **Zombie Waves:** Wave generation and configurable zombie spawning.
- **Greenhouse:** A dedicated section for managing plants.
- **Plant Collection:** Browse and explore available plants.
- **Quests:** Access the game's quest section.
- **Mini-Games:** Includes Beghouled and Vase Breaker.
- **Network Section:** A dedicated network-related section in the game interface.

## 🎮 Gameplay Preview

[Watch Gameplay Preview](screenshots/gameplay_gif.mp4)

## 📸 Screenshots

### Main Menu & Navigation

| Main Menu | Chapter Menu |
|:---:|:---:|
| ![Main Menu](screenshots/mainMenu.png) | ![Chapter Menu](screenshots/chapterMenu.png) |

| Levels Menu | Greenhouse |
|:---:|:---:|
| ![Levels Menu](screenshots/levelsMenu.png) | ![Greenhouse](screenshots/greenHouse.png) |

### Game Features

| Plant Collection | Quests |
|:---:|:---:|
| ![Plant Collection](screenshots/plantcolection.png) | ![Quests](screenshots/quests.png) |

| Mini-Game Menu | Vase Breaker |
|:---:|:---:|
| ![Mini-Game Menu](screenshots/MiniGameMenu.png) | ![Vase Breaker](screenshots/VaseBreaker-MiniGame.png) |

### Network

![Network Section](screenshots/shabake.png)

## 🎬 Gameplay Videos

Explore the gameplay and additional demonstrations:

- [Full Gameplay Video](screenshots/gamePlay.mp4)
- [Beghouled Mini-Game](screenshots/Beghouled-MiniGame.mkv)
- [Additional Gameplay Demonstration](screenshots/reactionShabakhahe.mp4)

## 🛠️ Technologies

- **Java** — Main programming language
- **LibGDX** — Game development framework
- **Gradle** — Build automation and dependency management

## 📂 Project Structure

The project follows a modular structure, separating the main game logic from the platform-specific launcher.

```text
PVZ2/
├── core/
│   └── src/main/java/com/pvz2/
│       ├── controller/
│       └── models/
├── lwjgl3/
├── config/
├── assets/
├── gradle/
├── build.gradle
└── settings.gradle
```

## 🚀 Getting Started

### Prerequisites

- Java Development Kit (JDK)
- IntelliJ IDEA or another Java IDE
- Gradle

### Running the Project

1. Clone the repository:

```bash
git clone https://github.com/GOLI-2007/AP_PVZ2.git
```

2. Open the project in IntelliJ IDEA.

3. Allow Gradle to synchronize the project and download its dependencies.

4. Run `Lwjgl3Launcher` to start the game.

Alternatively, if the Gradle wrapper and launcher task are available:

```bash
gradlew.bat lwjgl3:run
```

## 👥 Contributors

Developed as part of the Advanced Programming course by:

- [**Yasin Teymouri Kia**](https://github.com/yasin-2k7)
- [**Haniyeh Akbari**](https://github.com/HaniyehAkbari)
- [**Zahra Golafshani**](https://github.com/GOLI-2007)

---

**Developed as a collaborative Java and LibGDX game development project.** 🌱

**Developed as a collaborative Java and LibGDX game development project.** 🌱
