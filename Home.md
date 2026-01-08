<p align="center">
<img width="75%" src="https://raw.githubusercontent.com/SteamAchievementNotifier/SteamAchievementNotifier/refs/heads/master/img/santextlogo.svg">
</p>

<h1 align="center">Welcome to the Steam Achievement Notifier Wiki!</h1>

See below for help with common issues, frequently asked questions and in-depth information on settings and features.

<details>
<summary><h2>💡 Help</h2></summary>
<br/>

<details>
<summary>&emsp;⚠️ <b>Steam says the game is still running after it has closed</b></summary>
<hr/>

Steam Achievement Notifier needs to "release" data for the current game to allow Steam to quit the game correctly. To do this, it needs to know what executable (EXE) runs the current game.

<details>
<summary>💭 <b>Why does Steam Achievement Notifier need to know the game's EXE?</b></summary>
<br/>

> Steam Achievement Notifier needs to know the location of each game's EXE in order to track its status - i.e. whether it is still running or closed.
> 
> ℹ️ *EXEs are usually found automatically for each game, but as launch methods vary greatly between games on Steam, EXEs sometimes cannot be found automatically for certain games.*
> 
> While Steam Achievement Notifier is tracking a game, Steam essentially sees it as another "instance" of the same game. So, if Steam Achievement Notifier cannot check the status of the actual game's EXE, it doesn't know when the game is closed in order to "release" itself.
> 
> In this scenario, as Steam still sees Steam Achievement Notifier's instance of the game is open, it is unable to reset the game's status from "Playing" to "Closed" - causing Steam to think the game is still running.
</details>

When encountering this issue, there are multiple options:

> ℹ️ For more information on **Auto-Release Games**, see the [Settings & Features]() section

Add Auto-Release Game entry via window focus
-

> - If the ***Game EXE not found!*** notification appears when launching a game, click the notification to open an in-app dialog
> - Additionally, a similar dialog can be opened via the **System Tray icon** > *right-click* > **Auto-Release Game** (only available when a game is detected)
>    - Within this dialog, the current game can automatically be added to **Settings** > **Games** > **Auto-Release Games** by doing the following:
>        - Click the **Add** button
>        - A 5-second timer will start counting down
>        - Within these 5 seconds, focus the target game window
>        - Once the timer completes, a new **Auto-Release Games** entry will be added for the current game

Add Auto-Release Game entry manually
-

> - Go to **Settings** > **Games** > **Auto-Release Games**
> - Click **New...**
> - Add the game's *AppID* and expected EXE file
> - Click **Add** to create a new entry for the game

Release the game manually
-

> - Go to the **System Tray icon** > *right-click* > **Options** > **Release Game**
> - (Optional) An in-app dialog may appear to confirm release
<hr/>
</details>

<details>
<summary>&emsp;⚠️ <b>Notification sound can be heard, but notification cannot be seen, or notification only appears when tabbing out</b></summary>
<hr/>

If the game uses *DirectX 9/10/11*\*, ensure your in-game display setting is set to ***Borderless***/***Borderless Windowed*** (not ***Fullscreen***). Any application external to a ***Fullscreen*** game *cannot* display content above it\*.

> ℹ️ \*If the game uses *DirectX 12*, setting the in-game display mode to **Fullscreen** (but not **Exclusive Fullscreen**) should allow content to show above the game window, due to differences in the DX12 API vs previous versions. However, this may vary on a per-game basis, depending on implementation.

⚠️ If the game uses *Vulkan/OpenGL*, any other external application will not be able to display content above it\*, even when set to ***Borderless***/***Borderless Windowed*** in-game. However, some games give the option of using a different graphics API (such as *DirectX 12*) instead.
 
> ℹ️ \*As a workaround, converting a windowed game to ***Borderless*** using applications such as [Borderless Gaming](https://github.com/andrewmd5/Borderless-Gaming/releases/tag/9.6.0) will then allow games running under Vulkan/OpenGL to display content above the game window as normal.
<hr/>
</details>

<details>
<summary>&emsp;⚠️ <b>"Now Tracking" notification spawns repeatedly</b></summary>
<hr/>

When encountering this issue, try running **Steam Achievement Notifier (V1.9)** as Administrator:

> - Open the **Start Menu**
> - Type `Steam Achievement Notifier (V1.9)`
> - *Right-click*
> - Select **Run as Administrator**

If running as Administrator still does not resolve the issue, try enabling **Settings** > **Advanced** > **Alt. Process Mode**.
<hr/>
</details>

<details>
<summary>&emsp;⚠️ <b>"Now Tracking" notification reappears after the game closes</b></summary>
<hr/>

When a game is closed, if ***No Game Detected*** is initially displayed in the **Game Display** box (along with the **System Tray icon** displaying a red dot), but the **Now Tracking** notification spawns again soon afterwards, this would indicate that Steam is taking longer than usual to reset the status of the current game.

To fix this:

- Increase the value of **Settings** > **Advanced** > **Release Delay**

> ℹ️ This will ensure Steam Achievement Notifier waits the specified number of seconds before attempting to track the next game - therefore allowing Steam additional time to reset the status of the current game.
<hr/>
</details>

<details>
<summary>&emsp;⚠️ <b>"No Game Detected" displayed when a Steam game is currently running</b></summary>
<hr/>

Open **Settings** > **App Log**, then change the dropdown to `rust.log`.

If there is an error stating `Failed to execute "GetCimInstance" command: Error { kind: NotFound, message: "program not found" }`, this means **Windows** does not have an *environmental variable* set for **Powershell**.

In order to fix this issue, add a new *environmental variable* entry for **Powershell** on the system:

> 1. Type `env` into the **Start Menu**
> 2. When it appears, click *Edit the system environment variables*
> 3. Once the window opens, click the *Environmental variables...* button
> 4. Under the *System Variables* section at the bottom of the window that appears, select the ***Path*** entry
> 5. Click the *Edit...* button
> 6. Another window will appear. Click the *New* button, which will create an empty text field
> 7. Paste the following text into the text field: `%SYSTEMROOT%\System32\WindowsPowerShell\v1.0\`
> 8. Click the *OK* button\* on all opened windows to save the new *environmental variable*

> ⚠️ \* Ensure only *OK* is clicked, not *Cancel* - cancelling any of these windows will also cancel your changes!

> 9. Exit the app via **System Tray** > **Options** > **Exit**, then relaunch. Games should now be detected as normal!

If any other errors are appearing in `san.log`/`rust.log`/`sanhelper.log`, please report the issue via [GitHub](https://github.com/SteamAchievementNotifier/SteamAchievementNotifier/issues/new/choose) or [Discord](https://discord.gg/FxCFtpd3eu).

If the above does not solve the issue, you may be missing the [Latest Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-microsoft-visual-c-redistributable-version) (`VCRUNTIME140.dll`) on your system, as advised in [this GitHub Issue](https://github.com/ceifa/steamworks.js/issues/75#issuecomment-1497289791).

> ℹ️ To install, click the above link, then try installing both the `x86` and `x64` versions. Once complete, restart the application and re-test.
<hr/>
</details>

<details>
<summary>&emsp;⚠️ <b>Achievement titles/descriptions are shown in English when Steam is set to use a different language</b></summary>
<hr/>

Try manually specifying the **Language** setting for the current game:

> - Open **Steam** > **Library**
> - *Right-click* the game > **Properties**
> - On the **General** tab (selected by default), select your desired language from the **Language** dropdown menu

Alternatively, enable the **Settings** > **Language** > **Translate Achievements to Steam Language** setting. Enabling this setting will attempt to load locally-stored translations for achievements in the user's chosen Steam UI language.

> ℹ️ This may also be caused by [adding a game to the Library while Steam's language is set to **English**](https://github.com/ceifa/steamworks.js/issues/141#issuecomment-2168689532)
<hr/>
</details>

<details>
<summary>&emsp;⚠️ <b>Notification background is not transparent</b></summary>
<hr/>

If you have an NVIDIA graphics card:

> - Disable G-Sync if enabled
> - If you have changed any transparency-related settings within the NVIDIA Control Panel, try resetting them to default
> - Alternatively, setting all NVIDIA Control Panel settings to default appears to resolve this for some users

Otherwise, try deleting Steam Achievement Notifier's GPU cache:

> - Close Steam Achievement Notifier if it is open (via **System Tray icon** > *right-click* > **Exit**)
> - Open the Start menu
> - Type `%appdata%` and press Enter
> - In the window that appears, find the `steamachievementnotifierv1.9` folder and delete it
> - Launch Steam Achievement Notifier again
<hr/>
</details>

<details>
<summary>&emsp;⚠️ <b>Stream Notifications background is not transparent in OBS</b></summary>
<hr/>

> ℹ️ For more information on **Stream Notifications**, see the [Settings & Features]() section

To resolve this issue, first ensure you are using the latest version of OBS, as older versions may not support transparency when capturing windows.

Then, ensure you are using **Capture Method**: *Windows 10 (1903 and up)*. Other **Capture Methods** can introduce a non-transparent background when capturing windows.
<hr/>
</details>

</details>

<details>
<summary><h2>📢 FAQs</h2></summary>
<br/>

<details>
<summary>&emsp;💭 <b>How do I disable native Steam achievement notifications?</b></summary>
<hr/>

Steam allows notifications to be globally\* disabled via **Settings** > **Notifications** > **Show Notification Toasts...** > **Never**.

![steamnonotifications](https://github.com/user-attachments/assets/42557b02-d8a9-4044-99ad-1373a40cb0a6)

> ⚠️ \*Changing this setting to **Never** will disable all Steam notification types - including achievements, Friends & Chat messages, online statuses etc. This is how Valve have chosen to implement the notification system on their platform, so this is not something that is able to be changed or customised by users!
<hr/>
</details>

<details>
<summary>&emsp;💭 <b>Are other non-Steam launchers supported?</b></summary>
<hr/>

> 🚫 TLDR; No, only Steam is supported at this time.

Other game launchers - such as Epic Games, EA Play, Origin, Rockstar, Xbox, Playstation etc. - do not provide a way to access any user's platform stats - game-related or otherwise.

The reason we are able to access user/game stats on Steam is due to Valve explicitly creating and providing publicly-available APIs - i.e. Steamworks/Steam Web API - precisely for this purpose.

> ℹ️ This is why there are so many sites dedicated to displaying Steam platform/game data, and relatively very few (if any) sites regarding data on any of the other launcher platforms. Because Valve allows users safe and efficient access to this data, it is utilised in many more places!

Other launchers do not provide anything close to this, so the kind of data we can get for users/games on other platforms is either, at best, very limited, or non-existent.

Additionally, other platforms usually also contain their own achievement ecosystems - including notifications.
<hr/>
</details>

<details>
<summary>&emsp;💭 <b>Why do notifications not show over games set to Fullscreen mode?</b></summary>
<hr/>

When your in-game video settings are set to Fullscreen mode, the game is rendered in a DirectX\* window.

When a game is rendered this way, DirectX "owns" the screen - i.e. nothing can be shown above it, as this window replaces the usual desktop display methods.

> ℹ️ The switch from desktop to DirectX is usually visible - the whole screen will turn black momentarily while DirectX takes over.

Borderless windows are exactly as described - a maximised window without borders, which allow other windows to be shown above them.

Steam Achievement Notifier works by spawning an always-on-top window over your game. As above, games set to run in Fullscreen mode don't allow any other windows (such as notifications) to show over them - the notifications will appear if you switch to your desktop, but will not appear in-game.

This is why you need to set your game to Borderless when using Steam Achievement Notifier.

> ℹ️ \*Also applicable to Vulkan/OpenGL graphics APIs.
<hr/>
</details>

<details>
<summary>&emsp;💭 <b>Will showing notifications in Fullscreen mode ever be supported?</b></summary>
<hr/>

> 🚫 TDLR; Not currently due to potential anti-cheat risks and games moving away from "true" fullscreen

> ℹ️ If your game supports and is run in DirectX 12, notifications might be able to show above windows set to Fullscreen mode (depending on the implementation and available in-game display options). However, anything earlier than DX12 - e.g. DX11/DX9/Vulkan/OpenGL - will not.

Using Electron, there are ways to enable notifications to show within games set to Fullscreen mode.

However, due to the nature of Fullscreen graphics APIs, the only way to allow any other external window - such as a notification - to appear within a game is to "inject" code into the game window itself - i.e. create a texture within the game that mimics the content of the window you want to display.

This process is extremely complex, but the complexity is greatly reduced by using external libraries to carry out this "injection" process on behalf of another application.

By now, though, you have probably realised that modern games - especially those that utilise anti-cheat software - would likely look upon any attempt to "inject" external code into a game *very unfavourably*, to say the least. Whether injecting code into a game provides an in-game advantage to the player or not, running external software to do this kind of thing - no matter how innocent the reason behind it may be - could result in bad things happening to the user's account(s).

For this reason, I'm not overly keen to pursue this avenue of development unless there is a guaranteed way to ensure the safety of any user's account(s).

Additionally, modern games are widely adopting newer graphics APIs - namely DirectX 12 - which usually allows external content to be displayed on top of the game window in Fullscreen mode. As a result, the number of development hours needed to implement a "true" Fullscreen solution would not, in my opinion, be worth the effort solely to add support for old games, when there are plenty of free, safe and easy-to-use tools available that can work around these historic limitations.
<hr/>
</details>

<details>
<summary>&emsp;💭 <b>Will using Steam Achievement Notifier affect my Steam account?</b></summary>
<hr/>

> 🚫 TLDR; No, using Steam Achievement Notifier will not affect your Steam account!

Steam Achievement Notifier has no access to your Steam account, other than your achievement stats - these are accessed using internal Steam client data made available via the use of the Steamworks API.

Using Steamworks to get information about a user's stats is a method provided by Valve themselves, and there is no risk to user accounts by utilizing it!

> ℹ️ Steam Achievement Notifier cannot and will not ever carry out any action within Steam on behalf of the user - such as access your Steam account, message friends or make friend requests, initiate or accept trades, buy anything from the Store, access or store personal info, Steam points or saved payment information etc.
<hr/>
</details>

<details>
<summary>&emsp;💭 <b>Where are Steam Achievement Notifier's files stored on my PC?</b></summary>
<hr/>

All **Steam Achievement Notifier (V1.9)** app-generated files are extracted to a few different locations on your system, depending on your OS:

Installation Directory
-

The application is installed/extracted to the following directory:

> - **Windows**: `C:/Users/%username%/AppData/Local/Programs/steamachievementnotifierv1.9`
> - **Linux**\*: `~/tmp/.mount_Steam` (\*Extracted from portable AppImage - Only visible while app is running)

> ℹ️ On Windows, the uninstaller is also located here.

Application Data Files
-

This directory stores core files used by the application, such as:
> - `config.json`: Steam Achievement Notifier's main configuration file,
> - `customfiles`: The directory from which **Use Custom App Files** loads data

Core files are installed in the following directory:

> - **Windows**: `C:/Users/%username%/AppData/Local/Steam Achievement Notifier (V1.9)`
> - **Linux**: `~/.local/share/Steam Achievement Notifier (V1.9)`

> ℹ️ If not working correctly, you can close the app, and then either delete this directory, or rename it for backup (e.g. Steam Achievement Notifier (V1.9).old). The files will then be rebuilt from scratch on next launch!

Auto-Generated Electron Directory
-

This location contains files and folders created automatically by Electron:

> - **Windows**: `C:/Users/%username%/AppData/Roaming/steamachievementnotifierv1.9`
> - **Linux**: `~/.config/steamachievementnotifierv1.9`

<hr/>
</details>

</details>

<details>
<summary><h2>🏆 Settings & Features</h2></summary>
<br/>

<details>
<summary>&emsp;🏠 <b>Home Screen</b></summary>
<hr/>

<hr/>
</details>

<details>
<summary>&emsp;⚙ <b>Settings</b></summary>
<hr/>

<hr/>
</details>

<details>
<summary>&emsp;🎨 <b>Customiser</b></summary>
<hr/>

<hr/>
</details>

</details>