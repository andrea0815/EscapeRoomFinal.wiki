### Quick Links

- [Setup Guide](Setup)
- [Project Structure](Project-Structure)
- [Method Documentation](Method-Documentation)
- [Configurations](Configurations-&-Testing)
- [Testing](Configurations-&-Testing)

### Core Classes and Methods

This section provides detailed information about the core classes and methods in the project.

#### `Program.cs`

This is the entry point of the application. It contains the `Main` method to start the game.

```csharp
namespace EscapeRoom
{
    class Program
    {
        static void Main(string[] args)
        {
            // Entry point for the game
            Console.WriteLine("Welcome to Escape Room!");
            // Initialize game components and start the game
        }
    }
}
```

### Dialog

The `Dialog` namespace manages the dialog system in the game.

#### `Dialog.cs`

This class manages the dialog system.

```csharp
namespace EscapeRoom.Dialog
{
    public class Dialog
    {
        public string Text { get; set; }
        public List<Response> Responses { get; set; }

        public Dialog(string text)
        {
            Text = text;
            Responses = new List<Response>();
        }

        public void AddResponse(Response response)
        {
            Responses.Add(response);
        }
    }
} 
```

#### `DialogLoader.cs`

This class loads dialog data from configuration files.

```csharp
namespace EscapeRoom.Dialog
{
    public class DialogLoader
    {
        public static Dialog LoadDialog(string filePath)
        {
            // Logic to load dialog from file
        }
    }
}
```

#### `DialogNode.cs`

This class represents a node in the dialog tree.

```namespace EscapeRoom.Dialog
{
    public class DialogNode
    {
        public string Id { get; set; }
        public string Text { get; set; }
        public List<Response> Responses { get; set; }

        public DialogNode(string id, string text)
        {
            Id = id;
            Text = text;
            Responses = new List<Response>();
        }
    }
} 
```

#### `DialogSystem.cs`

This class coordinates the dialog interactions.

```csharp
namespace EscapeRoom.Dialog
{
    public class DialogSystem
    {
        private Dictionary<string, DialogNode> dialogNodes;

        public DialogSystem()
        {
            dialogNodes = new Dictionary<string, DialogNode>();
        }

        public void AddNode(DialogNode node)
        {
            dialogNodes[node.Id] = node;
        }

        public void StartDialog(string nodeId)
        {
            // Logic to start dialog
        }
    }
}
```

#### `Response.cs`

This class manages responses within the dialog system.

```csharp
namespace EscapeRoom.Dialog
{
    public class Response
    {
        public string Text { get; set; }
        public string NextNodeId { get; set; }

        public Response(string text, string nextNodeId)
        {
            Text = text;
            NextNodeId = nextNodeId;
        }
    }
}

```

### GameObjects

The `GameObjects` namespace contains classes representing various elements in the game.

#### `GameObject.cs`

This is the base class for all game objects.

```csharp
namespace EscapeRoom.GameObjects
{
    public abstract class GameObject
    {
        public string Name { get; set; }
        public int X { get; set; }
        public int Y { get; set; }

        public GameObject(string name, int x, int y)
        {
            Name = name;
            X = x;
            Y = y;
        }

        public abstract void Interact();
    }
}
```

#### `Player.cs`

This class represents the player in the game.

```csharp
namespace EscapeRoom.GameObjects
{
    public class Player : GameObject
    {
        public Player(string name, int x, int y) : base(name, x, y) {}

        public override void Interact()
        {
            // Logic for player interaction
        }
    }
}

```

Other classes in this namespace follow a similar pattern: `Box.cs`, `Floor.cs`, `Goal.cs`, `Key.cs`, `King.cs`, `Obstacle.cs`, `Trap.cs`.

#### `IGameObject.cs`

This interface defines common properties and methods for game objects.

```csharp
namespace EscapeRoom.GameObjects
{
    public interface IGameObject
    {
        string Name { get; set; }
        int X { get; set; }
        int Y { get; set; }
        void Interact();
    }
}
```

#### `GameObjectFactory.cs`

This class implements the factory pattern for creating game objects.

```csharp
namespace EscapeRoom.GameObjects
{
    public class GameObjectFactory : IGameObjectFactory
    {
        public GameObject Create(string type, string name, int x, int y)
        {
            // Logic to create game objects
        }
    }
}
```

#### `IGameObjectFactory.cs`

This interface defines a factory for creating game objects.

```csharp
namespace EscapeRoom.GameObjects
{
    public interface IGameObjectFactory
    {
        GameObject Create(string type, string name, int x, int y);
    }
}
```

#### `FileHandler.cs`

This class manages file operations.

```csharp
namespace EscapeRoom.Handler
{
    public class FileHandler
    {
        public static string ReadFile(string path)
        {
            // Logic to read file
        }

        public static void WriteFile(string path, string content)
        {
            // Logic to write file
        }
    }
}
```

#### `InputHandler.cs`

This class manages user input.

```csharp
namespace EscapeRoom.Handler
{
    public class InputHandler
    {
        public void ProcessInput(string input)
        {
            // Logic to process user input
        }
    }
}
```

### levels Directory

This directory contains level configuration files.

#### `level00.json`

```json
{
    "map": {
        "width": 35, // int
        "height": 8 // int
    },
    "gameObjects":{
        {
            "Type": 0,
            "Color": 5,
            "PosX": 3,
            "PosY": 1
        }
    },
    // Level specific configurations
}
```

Similar structure for `level01.json` and `level02.json`.

### Physics

The `Physics` namespace contains classes for managing movement mechanics.

#### `IMovement.cs`

This interface defines movement mechanics.

```csharp
namespace EscapeRoom.Physics

{
    public interface IMovement
    {
        void Move(int deltaX, int deltaY);
    }
}
```

### Rendering

The `Rendering` namespace contains classes for rendering the game and managing the game state.

#### `DialogField.cs`

This class handles dialog field rendering.

```csharp
namespace EscapeRoom.Rendering
{
    public class DialogField
    {
        public void Render()
        {
            // Logic to render dialog field
        }
    }
}
```

#### `ETypes.cs`

This class defines enum types for rendering.

```csharp
namespace EscapeRoom.Rendering
{
    public enum ETypes
    {
        Type1,
        Type2,
        // Other types
    }
}
```

#### `GameState.cs`

This class manages the state of the game.

```csharp
namespace EscapeRoom.Rendering
{
    public class GameState
    {
        public bool IsRunning { get; set; }

        public void Start()
        {
            IsRunning = true;
            // Logic to start the game
        }

        public void Stop()
        {
            IsRunning = false;
            // Logic to stop the game
        }
    }
}
```

#### `GameEngine.cs`

This class contains the core game engine logic.

```csharp
namespace EscapeRoom.Rendering
{
    public class GameEngine
    {
        public void Initialize()
        {
            // Initialize game engine
        }

        public void Update()
        {
            // Update game state
        }

        public void Render()
        {
            // Render game state
        }
    }
}

```

#### `LevelLoader.cs`

This class loads levels.

```csharp
namespace EscapeRoom.Rendering
{
    public class LevelLoader
    {
        public static void LoadLevel(string filePath)
        {
            // Logic to load level
        }
    }
}
```

#### `Map.cs`

This class manages the game map.

```csharp
namespace EscapeRoom.Rendering
{
    public class Map
    {
        public void Generate()
        {
            // Logic to generate map
        }

        public void Render()
        {
            // Logic to render map
        }
    }
}
```
