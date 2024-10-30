This document is an overview of how the project integrates with Steam.

## One-Time Setup

This section includes one-time setup instructions, the following section covers per-session instructions.

 * Install the open source [FacePunch.Steamworks](https://github.com/Facepunch/Facepunch.Steamworks). 
 * Install the [SteamPipe Local Content Server (LCS)](https://partner.steamgames.com/doc/sdk/uploading/local_content_server)
   * Set the `document_root` in `mongoose.conf` (found in the `tools/ContentServer` folder of the SteamWorks SDK)
   * Update the `Local` path in the SteamPipe configuration file (`app_build_2895630_Local.vdf` in the project root).
 * Create a file, `steam_dev.cfg` in the same directory that contains steam.exe (defaults to `C:\Program Files (x86)\Steam\`) and add `@LocalContentServer localhost` to it
 * Set a Scripting Define Symbol of `STEAMWORKS_ENABLED` (replace with `STEAMWORKS_DISABLED` to prevent steam support being compiled into the build)

To easily enable/disable the `STEAMWORKS_ENABLED` or `STEAMWORKS_ENABLED` defines you can click the "Enable/Disable Steamworks" button in the Game Stats Manager component (which is in the debug section of the inspector)

![image](https://github.com/user-attachments/assets/768dcbd3-a2b6-4094-820e-2144fc290b69)
 
## Per-Session Setup

This section covers setup that must be repeated each time you start a new development session.

 * Start the Mongoose web server (see `tools/ContentServer/Mongoos-3.1.exe` in your SteamWorks SDK installation folder)
 * Use the SteamPipe tool to build your game and upload it to your local server.

## Setting up 

## Steam Overlay

The [Steam Overlay](https://partner.steamgames.com/doc/features/overlay) is a piece of the Steam user interface that can be activated over the top of almost any game launched through Steam. It lets the user access the friends list, web browser, chat, and in-game DLC purchasing.

If you have set the Scripting Define Symbol of `STEAMWORKS_ENABLED` then the game will enable the Steam Overlay automatically.
