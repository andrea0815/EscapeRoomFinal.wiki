# Core Components

The EscapeRoom game is built using several core components, each responsible for specific functionalities. These components are primarily located in the `libs` directory.

## Dialog System

Located in the `libs/Dialog/` directory, this system manages in-game conversations.

- `Dialog.cs`: Represents a dialog instance.
- `DialogLoader.cs`: Loads dialog data from JSON files.
- `DialogNode.cs`: Represents a node in the dialog tree.
- `DialogSystem.cs`: Coordinates dialog interactions.
- `Response.cs`: Manages player responses in dialogs.

## Game Objects

Found in `libs/GameObjects/`, these classes represent various entities in the game.

- `GameObject.cs`: Base class for all game objects.
- `Player.cs`: Represents the player character.
- `Key.cs`: Represents collectible keys.
- `Box.cs`: Represents box objects in the game.
- `Floor.cs`: Represents floor tiles.
- `Goal.cs`: Represents the goal or exit point.
- `King.cs`: Represents the king character.
- `Obstacle.cs`: Represents obstacles in the game.
- `Trap.cs`: Represents trap objects.
- `IGameObject.cs`: Interface for game objects.
- `GameObjectFactory.cs`: Factory for creating game objects.
- `IGameObjectFactory.cs`: Interface for the game object factory.

## Handlers

Located in `libs/Handler/`, these classes manage file operations and user input.

- `FileHandler.cs`: Handles reading and writing files.
- `InputHandler.cs`: Processes user input.

## Physics

The `libs/Physics/` directory contains movement-related interfaces.

- `IMovement.cs`: Defines movement mechanics.

## Rendering

Found in `libs/Rendering/`, these classes manage game state and rendering.

- `DialogField.cs`: Handles rendering of dialog fields.
- `ETypes.cs`: Defines enumeration types used in rendering.
- `GameState.cs`: Manages the overall game state.
- `GameEngine.cs`: Contains core game logic and main game loop.
- `LevelLoader.cs`: Loads level data from JSON files.
- `Map.cs`: Manages and renders the game map.

## Configuration
### Dialog Config

The `libs/config/` directory contains configuration files.

- `dialog.json`: Stores dialog content and structure.

### Level Config

The `libs/levels/` directory contains JSON files for each game level.

- `level00.json`, `level01.json`, `level02.json`: Define the layout and objects for each level.

## Main Program

`game/Program.cs` serves as the entry point for the application, initializing and running the game.

## Testing

The `game/EscapeRoomTests/` directory contains unit tests for various components:

- `BoxTest.cs`: Tests for the Box game object.
- `FloorTests.cs`: Tests for the Floor game object.
- `GameObjectTests.cs`: General tests for game objects.
- `InputHandlerTest.cs`: Tests for the input handling system.
- `UnitTest1.cs`: Additional unit tests.

These components work together to create the complete EscapeRoom experience, from rendering the game world to managing player interactions and game progression. The modular structure allows for easy maintenance and expansion of the game's features.