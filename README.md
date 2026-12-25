<p align="center"><img src="assets/bot-logo.svg" alt="BoT Client" width="76" height="76"></p>
<h1 align="center">BoT Client Docs</h1>
<p align="center">An independent Windows launcher and in-game client for Minecraft Java Edition</p>
<p align="center"><b>Developer preview 0.8.1</b> · Windows x64 · Fabric 26.2</p>

BoT Client lets you keep separate setups for different ways to play. You can give a recording profile its own shaders, keep a practice profile lightweight, and use the same mouse sensitivity in both.

![BoT Client home screen showing three example profiles for practice, recording and survival](assets/home.png)

## Working with profiles

1. In **Home → Library**, choose **New profile**. Give it a name and select a preset. The current preview supports launching **26.2**. Other versions in the selector are previews.
2. Open the profile and choose **Add Content** to import local mods, resource packs or shaders. Check that each file supports your game version and loader. Only install mods from sources you trust.
3. In **Settings**, select the options you want to share and enable **Override settings**. Changes apply on the next launch. Turn overrides off to return to each profile’s own settings.

![Practice profile showing the version selector and installed content](assets/editor.png)

<details>
<summary>View shared video, controls and sound settings</summary>

![BoT Client settings showing individual options for shared overrides](assets/settings.png)

</details>

## In the game

The companion Fabric mod applies shared settings, displays a selected skin locally and adds a featured MazeKro entry to Multiplayer. Local skin changes do not update your Microsoft account or guarantee that other players see your selection. **Recently played** appears after you enter a world or server.

## Accounts and Java Edition access

**Microsoft sign-in is still in development.** BoT Client opens Microsoft’s sign-in page in your browser and also supports device codes. Minecraft Services currently rejects the app registration before the launcher can finish checking Java Edition ownership and retrieving the player profile.

The launcher needs Minecraft Services access to establish a game session, verify Java Edition ownership and load the correct player name and UUID. Microsoft and Xbox sign-in alone cannot complete those steps.

Preview 0.8.1 also allows unverified Guest play locally and on servers that accept guests. This is a known limitation of the preview. Every gameplay path needs authentication and ownership verification before public release.

## Data on your PC

- Profiles, imported content and settings stay on this PC. The launcher keeps up to 12 recent entries locally and shows up to six on Home. History can include server addresses, world names and game modes.
- Microsoft handles password entry. After successful verification, BoT Client uses Windows Data Protection to protect the saved refresh token and profile identifiers. **Accounts → Sign out** removes the saved session from this PC.
- Never post sign-in codes, tokens, personal account details or unredacted logs in public issues.

## Requirements and availability

The current Windows preview uses Microsoft Edge WebView2, Java 25 and an existing Modrinth installation of Minecraft Java Edition 26.2 with Fabric Loader 0.19.5. This repository contains documentation and example screenshots only. There is no public installer here.

---

BoT Client is an independent project. It is not an official Minecraft product and is not approved by or associated with Mojang or Microsoft.
