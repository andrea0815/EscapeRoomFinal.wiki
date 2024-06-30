The Dialog System is a crucial component of the EscapeRoom game, providing narrative context and player interaction. It's implemented using a branching structure, allowing for dynamic conversations.

## Structure

The dialog system is composed of several key classes:

1. `Dialog`: Represents a complete dialog instance.
2. `DialogNode`: Represents individual nodes in the dialog tree.
3. `Response`: Represents player response options.
4. `DialogSystem`: Manages the flow of conversations.
5. `DialogLoader`: Loads dialog data from JSON files.

## Dialog Flow

The dialog follows a branching structure, as illustrated in this flowchart:

![Dialog_Flowchart](https://github.com/andrea0815/EscapeRoomFinal/assets/92443529/0cded034-64f3-4014-a7fb-b3c0969759bf)

1. The conversation starts with the King introducing himself and offering information.
2. Players can choose different responses, leading to various branches of the conversation.
3. Players can ask for more details, inquire about the King's situation, or seek guidance on what to do next.
4. The system allows for looping conversations, enabling players to ask multiple questions or return to previous topics.

## Key Features

- **Branching Conversations**: Allows for multiple conversation paths based on player choices.
- **JSON-based Content**: Dialog content is stored in JSON files, allowing for easy updates and potential localization.
- **LINQ Integration**: Utilizes LINQ for efficient loading and management of dialog nodes.
- **Gameplay Integration**: The dialog system provides crucial gameplay information, such as objectives and narrative context.

## Implementation Details

- Dialog content is loaded from JSON files using the `DialogLoader` class.
- The `DialogSystem` class manages the current state of the conversation and transitions between nodes.
- Each `DialogNode` contains the text for that part of the conversation and a list of possible `Response` options.
- LINQ is used to efficiently query and manipulate the dialog data structures.

## Example Usage

```csharp
// Loading dialog data
var dialogData = DialogLoader.LoadDialog("path/to/dialog.json");

// Starting a conversation
dialogSystem.StartDialog(dialogData.RootNodeId);

// Processing player response
dialogSystem.ProcessResponse(playerChoiceIndex);
```

The Dialog System enhances the game experience by providing context, guidance, and narrative depth to the EscapeRoom challenge.