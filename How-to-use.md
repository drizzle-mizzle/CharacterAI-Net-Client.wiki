## Connecting to CharacterAI

```c#
string token = "_YOUR_AUTH_TOKEN_";
var client = new CharacterAIClient(token);

// Launch Puppeteer headless browser
await client.LaunchBrowserAsync(killDuplicates: true);

// Highly recommend to do this
AppDomain.CurrentDomain.ProcessExit += (s, args) => client.KillBrowser();

// Send message to a character
string characterId = "_CHARACTER_ID_";
var character = await client.GetInfoAsync(characterId);
var historyId = await client.CreateNewChatAsync(characterId);

if (historyId is null)
{
    return;
}

var characterResponse = await client.CallCharacterAsync(
    characterId: character.Id,
    characterTgt: character.Tgt,
    historyId: historyId,
    message: "Hello!"
    imagePath: // not working now
);

if (!characterResponse.IsSuccessful)
{
    Console.WriteLine(characterResponse.ErrorReason);
    return;
}

string message = characterResponse.Response.Text; // => "Hey!"
string userMessageUuid = characterResponse.Response!.LastUserMsgUuId // needed to perform "swipe" based on your last message

// Swipe
var newCharacterResponse = await client.CallCharacterAsync(
    characterId: character.Id,
    characterTgt: character.Tgt,
    historyId: historyId,
    parentMsgUuid: userMessageUuid // (!)
    imagePath: // not working now
);

string message = newCharacterResponse.Response.Text; // => "Holla!" second variation of character response
string userMessageUuid = newCharacterResponse.Response!.LastUserMsgUuId
string characterMessageUuid = newCharacterResponse.Response.UuId // needed to specify the message you're reffering to after "swipe"; not needed if no swipe was performed

// Respond on a message
var actuallyNewCharacterResponse = await client.CallCharacterAsync(
    characterId: character.Id,
    characterTgt: character.Tgt,
    historyId: historyId,
    primaryMsgUuId: characterMessageUuid // (!)
    imagePath: // not working now
);

```
## Getting character id
- Using browser
   - Open the chat with a character you need
   - In address bar locate and copy the text following by `/chat?char=...`
   
    ![image](https://user-images.githubusercontent.com/55811932/208032897-71a459f4-4db3-47b0-a042-d772a3f0c01b.png)

- Using SearchAsync
```c#
var searchResponse = await client.SearchAsync("Luka");

if (!searchResponse.IsSuccessful || searchResponse.IsEmpty)
{
    return;
}

var listOfCharacters = searchResponse.Characters;
var myCharacter = listOfCharacters.FirstOrDefault(character => character.Author == "drizzle_mizzle");
Console.WriteLine(myCharacter?.Name); // => Urushibara Luka
```