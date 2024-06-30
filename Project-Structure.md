### Quick Links

- [Setup Guide](Setup)
- [Project Structure](Project-Structure)
- [Method Documentation](Method-Documentation)
- [Configurations](Configurations-&-Testing)
- [Testing](Configurations-&-Testing)

The EscapeRoom project follows a modular structure, organized into several key directories and files:

```
EscapeRoomFinal/
├── ConsoleApp/
│   ├── Program.cs
│   └── ConsoleApp.csproj
├── Libs/
│   ├── Dialog/
│   │   ├── Dialog.cs
│   │   ├── DialogLoader.cs
│   │   ├── DialogNode.cs
│   │   ├── DialogSystem.cs
│   │   └── Response.cs
│   ├── GameObjects/
│   │   ├── GameObject.cs
│   │   ├── Player.cs
│   │   ├── Key.cs
│   │   ├── Door.cs
│   │   └── [Other game object classes]
│   ├── Handler/
│   │   ├── FileHandler.cs
│   │   └── InputHandler.cs
│   ├── Physics/
│   │   └── IMovement.cs
│   ├── Rendering/
│   │   ├── DialogField.cs
│   │   ├── GameState.cs
│   │   ├── GameEngine.cs
│   │   ├── LevelLoader.cs
│   │   └── Map.cs
│   ├── config/
│   │   ├── level00.json
│   │   ├── level01.json
│   │   └── level02.json
│   └── Libs.csproj
├── TestProject/
│   └── [Test files]
├── .gitignore
├── README.md
└── EscapeRoomFinal.sln
```

## Key Directories and Files

- **ConsoleApp**: Contains the main entry point of the application.
- **Libs**: Houses the core game logic and components.
  - **Dialog**: Manages the dialog system.
  - **GameObjects**: Defines various game entities.
  - **Handler**: Handles file operations and user input.
  - **Physics**: Defines movement mechanics.
  - **Rendering**: Manages game state and rendering.
  - **config**: Contains level configuration files.
- **TestProject**: Contains unit tests for the game.

This structure allows for easy maintenance, scalability, and separation of concerns within the project.