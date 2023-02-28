# SetupAsync
Performs `GetInfoAsync()` and `GetLastChatAsync()` (or `CreateNewChatAsync()` if `startWithNewChat` is `true`).

Automatically adds new chat to `Chats` list and fills `CurrentCharacter` info.

Returns `SetupResult`.

### Parameters:
- **characterId** _(optional)_ - if provided, setups a certain character, either re-setups current character.
- **startWithNewChat** _(optional)_ - if `true`, creates new chat instead of searching for the last one.

# Reset
Short version of `SetupAsync()` for a current character. Forgets all `Chats`, performs `CreateNewChatAsync()` and adds new chat to the `Chats` list. 

Returns `SetupResult`.

# CallCharacterAsync
Sends message to a character.

Returns `CharacterResponse`.

### Parameters:
- **message** _(optional)_ - text message
- **imagePath** _(optional)_ - relative path to an uploaded image (see `UploadImageAsync()`).
- **historyId** _(optional)_ - if provided, sends message to certain chat, either to the first added in `Chats`.
- **parentMsgId** _(optional)_ - id of the last user message. Used to perform "swipe" - generate new reply on for the same message. You can get it from `CharacterResponse.LastUserMsgId`. If provided, `message`, `imagePath` and `primaryMsgId` will be ignored.
- **primaryMsgId** _(optional)_ - id of the message you want to reply on (unneeded if no "swipe" was performed).

### Code example:
```c#
// Send message
var characterResponse = integration.CallCharacterAsync("hey"); // => "Hello!"
// Fetch another reply
var anotherCharacterResponse = integration.CallCharacterAsync(parentMsgId: characterReply.LastUserMsgId); // => "Hola!"
// Respond on the second reply
var primaryMsg = anotherCharacterResponse.Replies.First();
var newCharacterResponse = integration.CallCharacterAsync("Amigo!", primaryMsgId: primaryMsg.Id);
```

# GetInfoAsync
Gets all info about a character.

Returns new `Character`.

### Parameters:
- **characterId** _(optional)_ - if provided, gets info about a certain character, `CurrentCharacter.Id` is used by default.

# GetLastChatAsync
Gets last dialog with a character. If no dialogs found, performs CreateNewChatAsync().

Returns **history id** or `null`

### Parameters:
- **characterId** _(optional)_ - if provided, gets dialogs with a certain character, `CurrentCharacter.Id` is used by default.

# CreateNewChatAsync
Creates new dialog with a character.

Returns **history id** or `null`

### Parameters:
- **characterId** _(optional)_ - if provided, creates dialog with a certain character, `CurrentCharacter.Id` is used by default.

# GetHistoriesAsync
> currently not working
### Parameters:
- **characterId**

# SearchAsync()
Searches for a character by it's name or description.

Returns `SearchResponse` with a list of `Character`s

### Parameters:
- **query** - text prompt

# UploadImageAsync
Uploads image on a server before it could be sent to a character.

Returns relative path to an uploaded image or `null`

### Parameters:
- **img** - image file as byte array (`byte[]`)