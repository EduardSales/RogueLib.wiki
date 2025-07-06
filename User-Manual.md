Here you'll find an in-depth guide to understanding how to use the library.

### Design

Once the library is included in your project, you can start collecting data. All data collection is handled through calls to the **Vault** instance, which is a static class and therefore does not need to be passed around by reference.

## Run

The `Run` class represents a single run of the whole session in your roguelike game. It is designed to store all relevant information about what happens during a run, such as the character being used, the game seed, items collected, and any other custom specifications you wish to track.

A `Run` is automatically created by calling the `Vault.Instance.AddRun()` method. Once created, the `Run` is considered the active session until a new one is started.

### Properties

- **CharacterName** (`string`)  
  The name of the character associated with this run. Optional.

- **Seed** (`string`)  
  Stores the seed or identifier used to generate procedural content for this run.

- **Items** (`List<string>`)  
  A list of item names collected during the run.

- **RunSpecs** (`Dictionary<string, string>`)  
  Stores any custom specifications (such as difficulty, modifiers, or game mode) associated with the run.

### Methods

#### AddRunSpecs(string key, string value)

Stores a custom specification for the run. For example, this can include difficulty level, special conditions, or any other metadata.

- **Parameters**:  
  - `key` (string): the name of the specification  
  - `value` (string): the value of the specification

- **Returns**: void

- **Example**:  
```c#
Vault.Instance.GetCurrentRun().AddRunSpecs("Difficulty", "Hard");
```

#### AddItem(string itemName)

Registers a new item collected during the run.

- **Parameters**:  
  - `itemName` (string): the name of the collected item

- **Returns**: the current run

- **Example**:  
```c#
Vault.Instance.GetCurrentRun().AddItem("Sword of Destiny");
```

### ItemDefinition
### Usage Guidelines

- A `Run` should be created at the beginning of each play session.
- Use `AddItem()` to register each new item obtained by the player.
- Use `AddRunSpecs()` to define important attributes of the run such as difficulty, game mode, or other gameplay modifiers.
- Avoid modifying the `Runs` list directly; always use the provided methods through the `Vault` to ensure data consistency.

### Example

The following example shows how to create a run, assign a character, add specifications, and register collected items:

```c#
// Start a new run with character name
Vault.Instance.AddRun("Hero");

// Set a custom specification
Vault.Instance.GetCurrentRun().AddRunSpecs("Difficulty", "Hard");

// Add items as the run progresses
Vault.Instance.GetCurrentRun().AddItem("Iron Sword");
Vault.Instance.GetCurrentRun().AddItem("Health Potion");
```


