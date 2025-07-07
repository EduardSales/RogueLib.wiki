## Demo installation 
You can download a demo package to quickly test the library in Unity:

1. Go to the [Release page](https://github.com/EduardSales/RogueLib/releases) and download the file named Demo.
2. Extract the downloaded archive.
3. Inside, you will find a Unity package. Import this package into your Unity project.

## Content
The package includes:
- a `Prefabs` folder with some images
- a `Scenes` folder with a preconfigured test scene named `RogueLib_Demo_Scene`
- a `_Scripts` folder with the necessary scripts to make the library work

## Project structure
The project is driven by two main scripts. This organization is intentional to avoid having to jump between many scripts to find the relevant logic. These scripts contain functions that represent the key events that might happen during a game session. To trigger these events during testing, buttons are used.

## Scene organization
The provided scene includes, apart from the default Unity objects (such as the camera and the EventSystem), several `Canvas` objects. Each canvas represents a different game screen, and inside each screen there are buttons corresponding to the possible actions for that screen.

Additionally, the scene contains some visual elements, like the player character, and finally a `Manager` object, which is responsible for holding the scripts that control the demo’s functionality.

## Scripts overview
The demo project relies on two main scripts:
- **ChangeLevel**
This is a simple script whose only responsibility is changing the current level (represented as an integer, 0, 1, or 2). When the level changes, it also updates certain colors in the scene to visually reflect the new level.
- **GameController**
This script implements the core game logic and calls the functions from the library described in the [User Manual](https://github.com/EduardSales/RogueLib/wiki/User-Manual)

> **Note:** All code that belongs to the library itself is marked with the comment `//RogueLib`. This helps you quickly identify which parts are related to the library and which are purely for the demo.
