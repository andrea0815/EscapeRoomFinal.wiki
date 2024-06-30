The EscapeRoom game features three distinct levels, each increasing in complexity and challenge. The levels are designed to progressively introduce new elements and test the player's skills.

## Level Structure

Each level is defined in a JSON file located in the `Libs/config/` directory:
- `level00.json`
- `level01.json`
- `level02.json`

These files contain the layout, object placements, and specific configurations for each level.

## Level Progression

### Level 1: Introduction

![Level1_Startpos](https://github.com/andrea0815/EscapeRoomFinal/assets/92443529/bfb10713-293e-4ede-9635-ac39a8839e4d)

- Simple layout to familiarize players with game mechanics
- Clear objective: "Search for the key to unlock the door"
- Basic obstacles and a straightforward path
- Introduces core game elements: player character, key, and exit


### Level 2: Increased Complexity

![Level2Startpos](https://github.com/andrea0815/EscapeRoomFinal/assets/92443529/0643ce92-978f-4986-baf4-4f37e27a7637)

- More intricate layout with additional rooms and pathways
- Introduction of new elements such as fences and boxes
- Requires more exploration and problem-solving


### Level 3: Advanced Challenge

![Level3Startpos](https://github.com/andrea0815/EscapeRoomFinal/assets/92443529/b151e04c-463e-443d-af32-2424a90208ac)

- Most complex layout featuring one large room with different areas
- Introduction of advanced obstacles like lava pools
- Tests players' mastery of game mechanics and problem-solving skills


## Common Elements Across Levels

- Player character: ☻
- Key: ⚲
- Exit: Yellow door
- Time limit: 4 minutes total for all three levels

## Level Loading and Rendering

The `LevelLoader` class in `Libs/Rendering/LevelLoader.cs` is responsible for parsing the level JSON files and creating the game world. The `Map` class in `Libs/Rendering/Map.cs` handles the rendering of each level.

## Customizing Levels

To modify or create new levels:

1. Edit or create a new JSON file in the `Libs/config/` directory.
2. Define the map dimensions, object placements, and any special properties.
3. Update the `LevelLoader` class if new object types or properties are introduced.

Example level JSON structure:

```json
{
    "map": {
        "width": 35,
        "height": 8
    },
    "gameObjects": [
        {
            "Type": 0,
            "Color": 5,
            "PosX": 3,
            "PosY": 1
        },
        // More game objects...
    ]
}
```

The level design system allows for easy creation and modification of levels, providing flexibility for future expansions and community-created content.