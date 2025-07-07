
## Basic Usage

Once the library is included in your project, you can start collecting data using the Vault instance. Since it is static, you do not need to pass it around by reference.

## Run
The `Run` class represents the runs played during sessions in your roguelike game. It is designed to store all relevant information about what happens during a run, such as the character being used, the game seed, items collected, and any other custom specifications you wish to track.

A `Run` is automatically created by calling the `Vault.Instance.AddRun()` method. Once created, the `Run` is considered the active one untill a new one is started.

### Properties
- **Character name** (`string`)

The name of the character associated with this run. Optional.
- **Seed**(`string`)

Stores the seed or identifier used to generate procedural content for the run.
- **Items**(`List<Item>`)

A list of the items collected during the run.
- **PickUps**(`List<PickUp>`)

A list of the pickups collected during the run.
- **RunSpecs**(`Dictionary<string, string>`)

Stores any custom specifications (such as difficulty, modifiers, or game mode) associated with the run.

### Methods
`AddRunSpecs(string key, string value)`

Stores a custom specification for the run. For example, this can include difficulty level, special conditions, or any other metadata.

- **Parameters**:
  - `key`: The name of the specification
  - `value`: the value of the specification
- **Example**:
```c#
Vault.Instance.GetCurrentRun().AddRunSpecs("Dificulty", "Hard");
```

## Basic Usage

Once the library is included in your project, you can start collecting data using the Vault instance. Since it is static, you do not need to pass it around by reference.

### New Run

To start collecting data, you need to start a new run:

```c#
Vault.Instance.AddRun();
```

If your game uses different characters, you can specify the character like this:

```c#
Vault.Instance.AddRun("CharacterName");
```

### Finding the Current Run

After creating a run, you will want to add data to it. To get the current run:

```c#
Run currentRun = Vault.Instance.GetCurrentRun();
```

If you want to manually get another run:

```c#
Run previousRun = Vault.Instance.runs[index];
```

### Seed

If your runs use a seed for procedural generation or randomness, you can assign it like this:

```c#
Vault.Instance.GetCurrentRun().SetSeed("SeedValue");
```

### Run Specifications

If your game has more information you wish to log (such as difficulty), you can add run specifications. Each specification is a key-value pair of strings:

```c#
Vault.Instance.GetCurrentRun().AddRunSpecs("Difficulty", "Hard");
```

### Items

When the player collects an item, you can add it to the current run:

```c#
Vault.Instance.GetCurrentRun().AddItem(new Item("ItemName"));
```

If you want to define item types with specific fields, you can use the ItemDefinition class, which is also static:

```c#
ItemDefinition.DefineItemTypes("Swords", "Damage", "Poison");
```

Then you can add an item of that type:

```c#
Vault.Instance.GetCurrentRun().AddItem(new Item("Swords", "Iron Sword", 5, "Poisoned"));
```

### PickUps

Pickups represent values that can increase or decrease during a run (for example coins, bombs, keys). You can retrieve or create them automatically:

```c#
Vault.Instance.GetCurrentRun().GetPickUp("Coin");
```

You can then modify their amount:

```c#
Vault.Instance.GetCurrentRun().GetPickUp("Coin").AddToPickUp(5);
Vault.Instance.GetCurrentRun().GetPickUp("Coin").RemoveFromPickUp(1);
```

### Progress

You can log progress entries (like journal entries) to keep track of relevant events during the run:

```c#
Vault.Instance.GetCurrentRun().AddProgress($"Killed {bossName} and advanced to world: {worldName}");
```

### Highlights

If the player achieves a milestone and you want to highlight it:

```c#
Vault.Instance.GetCurrentRun().AddRunHightlight("Head Hunter", "Killed a boss for the first time");
```

### EndMessage

At the end of a run, you can set a message explaining why it ended:

```c#
Vault.Instance.GetCurrentRun().SetEndMessage("Player died to {enemyName} on planet {levelName}");
```

### Error

If unexpected errors occur and you want to log them:

```c#
Vault.Instance.GetCurrentRun().AddError("Some unexpected error");
```

## Generate Report

Click here for a [Report usage](https://github.com/EduardSales/RogueLib/wiki/Report-Usage-Examples).

When the player finishes the testing session, you can generate a report summarizing all the data from all runs during that session.

Available methods:

- GeneratePDFReport(string path)
  Generates a PDF report.

- GenerateTXTReport(string path)
  Generates a plain TXT report.

- GenerateCSVReport(string path)
  Generates a CSV report.

Example:

```c#
Vault.Instance.GeneratePDFReport("path/report.pdf");
Vault.Instance.GenerateTXTReport("path/report.txt");
Vault.Instance.GenerateCSVReport("path");
```
