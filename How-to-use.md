### Make sure your `Main` function look like this
```cs
private static int Main(string[] args)
{
    // https://github.com/tmds/Tmds.ExecFunction?tab=readme-ov-file#usage
    if (ExecFunction.IsExecFunctionCommand(args))
        return ExecFunction.Program.Main(args);

    ...

    return 0;
}
```

## Connecting to CharacterAI

```cs
string token = "_YOUR_AUTH_TOKEN_";
string characterId = "_CHARACTER_ID_";

// Initialize client
var client = await new CaiClient().ConnectAsync();
AppDomain.CurrentDomain.ProcessExit += (_, _) => client .Dispose();

// Get info about character
var getInfoResponse = await client.GetInfoAsync(characterId, token);
if (!getInfoResponse.IsSuccessful)
{
    Console.WriteLine(getInfoResponse.ErrorReason);
    return;
}

var character = getInfoResponse.Character;

// Find the last chat
var historyId = await client.GetLastChatAsync(characterId, token);

// Create a new chat
var historyId = await client.CreateNewChatAsync(characterId, token);

var characterResponse = await client.CallCharacterAsync(
    characterId: character.Id,
    characterTgt: character.Tgt,
    historyId: historyId,
    message: "Hello!"
);

if (!characterResponse.IsSuccessful)
{
    Console.WriteLine(characterResponse.ErrorReason);
    return;
}

string message = characterResponse.CharacterMessage.Text; // => "Hey!"
string userMessageUuid = characterResponse.LastUserMsgUuId; // needed to perform "swipe" based on your last message

// Swipe
var newCharacterResponse = await client.CallCharacterAsync(
    characterId: character.Id,
    characterTgt: character.Tgt,
    historyId: historyId,
    parentMsgUuid: userMessageUuid // (!)
);

string message = newCharacterResponse.CharacterMessage.Text; // => "Holla!" second variation of character response
string userMessageUuid = newCharacterResponse.LastUserMsgUuId;
string characterMessageUuid = newCharacterResponse.CharacterMessage.UuId // needed to specify the message you're reffering to after "swipe"; not needed if no swipe was performed

// Respond on a message
var actuallyNewCharacterResponse = await client.CallCharacterAsync(
    characterId: character.Id,
    characterTgt: character.Tgt,
    historyId: historyId,
    primaryMsgUuId: characterMessageUuid // (!)
);

```
## Getting character id
- Using browser
   - Open a chat with the character you need
   - In address bar locate and copy the text following by `/chat?char=...` (`chat2` wont work)
   
    ![image](https://user-images.githubusercontent.com/55811932/208032897-71a459f4-4db3-47b0-a042-d772a3f0c01b.png)

- Using SearchAsync
```cs
var searchResponse = await client.SearchAsync("Luka", token);

if (!searchResponse.IsSuccessful || searchResponse.IsEmpty)
{
    return;
}

var listOfCharacters = searchResponse.Characters;
var myCharacter = listOfCharacters.FirstOrDefault(character => character.Author == "drizzle_mizzle");
Console.WriteLine(myCharacter?.Name); // => Urushibara Luka
```