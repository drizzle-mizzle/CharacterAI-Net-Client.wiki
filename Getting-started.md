#### ⚡ If you want to run it on **Linux**, first you'll need to install all [Puppeteer dependencies](https://github.com/puppeteer/puppeteer/blob/main/docs/troubleshooting.md#chrome-headless-doesnt-launch-on-unix)
1. Create [CharacterAI](https://beta.character.ai/) account if you don't have one.
2. Sign in, open DevTools (`<Ctrl+Shift+J>` in Chrome) and get your auth token as it described [**here**](https://github.com/drizzle-mizzle/CharacterAI-Discord-Bot/discussions/139#discussioncomment-6494643)
3. [Download .dll library](https://github.com/drizzle-mizzle/CharacterAI.Net/releases/latest).
4. Add it to your project:
   * Right-click on your project in Visual Studio's Solution Explorer
   * Click `Add Reference`
   * Click `Browse`
   * Locate and select `CharacterAI.dll`
5. Install `Newtonsoft.Json`, `PuppeteerSharp` and `PuppeteerExtraSharp` NuGet packages.
6. Read [How to use](https://github.com/drizzle-mizzle/CharacterAI.Net-API-Wrapper/wiki/How-to-use)