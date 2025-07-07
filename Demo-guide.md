This demo is intended for unity 6000.0.38f1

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

## User Interface Flow

Once everything is set up, you can press **Play** in the Unity editor to start testing the scene. The interface will begin on a screen where you can either create a new run or export the current session in one of three formats: PDF, TXT, or CSV.

Let’s go through the interface loop step by step:

1. **Create a Run**  
   After creating a run, you will be able to choose between two characters and select the difficulty level for the game.

   > **Note:** Both the character choice and the difficulty setting are purely visual and do not affect the gameplay logic.

2. **Hall Screen**  
   Once your run is created and configured, you will see a “hall” where you can choose which room to enter next. On the far right, you will find the **shop**, where you can buy items like:  
   - a sword  
   - a totem (grants one extra life)  
   - a shield (adds 2 health)  
   - pick-ups like keys and bombs

   You will spend coins to buy these. Coins can be earned in two other rooms:

   - **Middle Room (enemy fight):**  
     Here you will see your current health and three actions:  
     - *Kill the enemy*: rewards 2 coins and returns you to the hall  
     - *Take damage*: reduces your health by 1. If your health reaches 0 and you have no totems, you will die and have to start a new run  
     - *Run away*: lets you leave the room without losing health or gaining coins

   - **Left Room (boss fight):**  
     Here you will face the floor boss with two choices:  
     - *Kill the boss*: rewards 5 coins and an extra totem  
     - *Take damage*: same as above, lose 1 health

     After defeating the boss, you will enter a screen where you can choose the next level: **Dungeon** or **Forest**. Depending on your choice, the background color and the final boss will change, but the core gameplay remains the same.

## Exporting the Session

When you have finished your run, instead of starting a new game, you can choose in which format you would like to export the report (PDF, TXT, or CSV) and click the corresponding button. This will generate a local file with the chosen format (or all three formats if you wish).  

By default, the interface saves reports in `Application.persistentDataPath`, using the specified name and format. It will also print a debug message with the full path so you can easily copy and locate the file on your machine.  

If you would like to change the default save path, you can edit the `GenerateReport` function at the end of the `GameController` script and specify a new path there.

Click here for a guide on [Report usage](https://github.com/EduardSales/RogueLib/wiki/Report-Usage-Examples).