### Quick Links

- [Setup Guide](Setup)
- [Project Structure](Project-Structure)
- [Method Documentation](Method-Documentation)
- [Configurations](Configurations-&-Testing)
- [Testing](Configurations-&-Testing)

## Configurations

#### `libs/config/dialog.json`

This file contains dialog-related settings.

```json
{

"dialog1": "King: Hello fellow, I need your help to escape this prison. Do you need more information?",

"dialog2": "King: Sure, what do you want to know?",

"dialog3": "King: I was imprisoned here for a crime I didn't commit. I need to escape to prove my innocence.",

"dialog4": "King: You have to find the key to open the door. They are both yellow, so you can't miss them.",

"dialog5": "King: Do you need some more information?",

"dialog6": "King: Good luck, fellow!"

}
```

#### `libs/levels/level00.json`

```json
{
    "map": {
        "width": 35,
        "height": 8
    },
    "gameObjects":{
        {
            "Type": 0,
            "Color": 5,
            "PosX": 3,
            "PosY": 1
        },
        ! All other game objects are defined similarly, with their specific configurations !
    }
}

```

Equivalent structure for `level01.json` and `level02.json`.


## Testing

The `EscapeRoomTests` directory contains unit tests for the game application. To run the tests, use the following command:

```bash
dotnet test
```

##### Adding Tests

To add new tests, create a new test class in the `EscapeRoomTests` directory and write test methods using the xUnit framework.
