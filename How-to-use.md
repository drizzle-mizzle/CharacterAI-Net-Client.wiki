## Connecting to CharacterAI

```c#
static void Main(string[] args)
    => new Program().MainAsync().GetAwaiter().GetResult();

private async Task MainAsync()
{
    string token = "_YOUR_AUTH_TOKEN_";
    var integration = new Integration(token);

    // Launch Puppeteer Chrome
    await integration.LaunchChromeAsync();

    // Quick setup
    var setupResult = await integration.SetupAsync(characterId: "_YOUR_CHARACTER_ID_", startWithNewChat: true);

    if (!setupResult.IsSuccessful)
    {
        // handle error
        Console.WriteLine(setupResult.ErrorReason);
        return;
    }

    // Sending message
    var characterResponse = await integration.CallCharacterAsync(message: "Hello!");

    if (!characterResponse.IsSuccessful)
    {
        // handle error
        Console.WriteLine(characterResponse.ErrorReason);
        return;
    }

    string reply = characterResponse.Replies.First().Text;
    Console.WriteLine(reply); // => "Hey!"

    await Task.Delay(-1);
}
```
## Getting character id
- Using browser
   - Open the chat with a character you need
   - In address bar locate and copy the text following by `/chat?char=...`
   
    ![image](https://user-images.githubusercontent.com/55811932/208032897-71a459f4-4db3-47b0-a042-d772a3f0c01b.png)

- Using SearchAsync
```c#
var searchResponse = await integration.SearchAsync("Luka");

if (!searchResponse.IsSuccessful || searchResponse.IsEmpty)
{
    // handle problem
    Console.WriteLine(searchResponse.ErrorReason);
    return;
}

var listOfCharacters = searchResponse.Characters;
var myCharacter = listOfCharacters.FirstOrDefault(character => character.Author == "drizzle_mizzle");
Console.WriteLine(myCharacter?.Name); // => Urushibara Luka
```