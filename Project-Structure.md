The EscapeRoom project follows a modular structure, organized into several key directories and files:

```md
EscapeRoomFinal/
├── game/
│   ├── bin/
│   ├── EscapeRoomTests/
│   │   ├── BoxTest.cs
│   │   ├── EscapeRoomTests.csproj
│   │   ├── FloorTests.cs
│   │   ├── GameObjectTests.cs
│   │   ├── InputHandlerTest.cs
│   │   └── UnitTest1.cs
│   ├── obj/
│   ├── Properties/
│   │   └── AssemblyInfo.cs
│   ├── game.csproj
│   ├── game.sln
│   ├── Program.cs
│   └── README.md
├── libs/
│   ├── bin/
│   │   └── Debug/
│   │       └── net8.0/
│   │           ├── libs.deps.json
│   │           ├── libs.dll
│   │           └── libs.pdb
│   ├── config/
│   │   └── dialog.json
│   ├── Dialog/
│   │   ├── Dialog.cs
│   │   ├── DialogLoader.cs
│   │   ├── DialogNode.cs
│   │   ├── DialogSystem.cs
│   │   └── Response.cs
│   ├── GameObjects/
│   │   ├── Box.cs
│   │   ├── Floor.cs
│   │   ├── GameObject.cs
│   │   ├── GameObjectFactory.cs
│   │   ├── Goal.cs
│   │   ├── IGameObject.cs
│   │   ├── IGameObjectFactory.cs
│   │   ├── Key.cs
│   │   ├── King.cs
│   │   ├── Obstacle.cs
│   │   ├── Player.cs
│   │   └── Trap.cs
│   ├── Handler/
│   │   ├── FileHandler.cs
│   │   └── InputHandler.cs
│   ├── levels/
│   │   ├── level00.json
│   │   ├── level01.json
│   │   └── level02.json
│   ├── obj/
│   ├── Physics/
│   │   └── IMovement.cs
│   ├── Rendering/
│   │   ├── DialogField.cs
│   │   ├── ETypes.cs
│   │   ├── GameEngine.cs
│   │   ├── GameState.cs
│   │   ├── LevelLoader.cs
│   │   └── Map.cs
│   ├── libs.csproj
│   └── libs.sln
├── .gitignore
├── LICENSE
└── README.md
```

## Key Directories and Files

- **game**: Contains the main game application and test project.
  - **EscapeRoomTests**: Houses unit tests for various game components.
  - **Program.cs**: The main entry point of the game application.

- **libs**: Contains the core game logic and components.
  - **bin**: Compiled binary files.
  - **config**: Configuration files, including dialog settings.
  - **Dialog**: Manages the dialog system.
  - **GameObjects**: Defines various game entities.
  - **Handler**: Handles file operations and user input.
  - **levels**: Contains JSON files for level configurations.
  - **Physics**: Defines movement mechanics.
  - **Rendering**: Manages game state and rendering.

- **README.md**: Project overview and documentation.
- **.gitignore**: Specifies intentionally untracked files to ignore.
- **LICENSE**: Contains the project's license information.

This structure allows for easy maintenance, scalability, and separation of concerns within the project. The separation of the game application (`game` directory) and the core library (`libs` directory) provides a clear distinction between the main executable and the reusable game components.