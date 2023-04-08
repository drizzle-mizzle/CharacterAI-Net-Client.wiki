0. If you need to run it on **Linux**, first you'll need to install [Puppeteer dependencies](https://github.com/puppeteer/puppeteer/blob/main/docs/troubleshooting.md#chrome-headless-doesnt-launch-on-unix)
1. Create [CharacterAI](https://beta.character.ai/) account if you don't have one.
2. Sign in, open DevTools (`<Ctrl+Shift+J>` in Chrome), find `Network` page and go to the `Fetch/XHR` section.

    ![image](https://user-images.githubusercontent.com/55811932/212528975-9a162993-9c70-4e18-aab1-68a9df09f69e.png)

3. Reload the page *(DevTools should remain open)*.
4. Now you should see a list of requests. Locate `auth0/` and open it's `Response`/`Preview` page.

    ![image](https://user-images.githubusercontent.com/55811932/208904061-f2628020-3e77-4f01-865b-809a8234c70b.png)

5. That's your accout auth token. Copy it and save somewhere else.

   ![image](https://user-images.githubusercontent.com/55811932/208904455-8331a2d5-5160-448e-9464-77fb62d410b7.png)

6. [Download .dll library](https://github.com/drizzle-mizzle/CharacterAI.Net/releases/latest).
7. Add it to your project:
   * Right-click on your project in Visual Studio's Solution Explorer
   * Click `Add Reference`
   * Click `Browse`
   * Locate and select `CharacterAI.dll`
8. Install `Newtonsoft.Json` NuGet package.