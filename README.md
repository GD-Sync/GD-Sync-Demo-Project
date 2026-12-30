# GD-Sync Demo Project

A 3D co-op game made with [GD-Sync](https://github.com/GD-Sync/GD-Sync), a multiplayer plugin for Godot 4. Use it to see how a complete multiplayer game is put together, or as a starting point for your own.

**[Website](https://www.gd-sync.com)** · **[Documentation](https://www.gd-sync.com/docs/getting-started)** · **[Discord](https://discord.gg/ZqzW2PEJVW)**

<p align="center">
	<a href="https://www.gd-sync.com"><img src="https://cdn.prod.website-files.com/6446f1fc3506fe60c40890e9/69efaed8bd3adc4ec4c537e7_GDSyncThumbnail.avif" alt="GD-Sync, a multiplayer plugin for Godot 4" width="80%" /></a>
</p>

## Run the demo

You need Godot 4.6 or newer. The GD-Sync plugin is included.

1. Download or clone this repository and open it in Godot.
2. Create a [free account](https://www.gd-sync.com/signup) and an API key on the website.
3. Enter the public and private key in **Project > Tools > GD-Sync**. A new key can take up to 5 minutes to become active.
4. In **Debug > Customize Run Instances**, enable multiple instances and set the amount to 2.
5. Press play. Create a lobby in one window and join it in the other.

To try it without an account, skip steps 2 and 3 and replace `GDSync.start_multiplayer()` with `GDSync.start_local_multiplayer()` in `Menus/main_menu.gd`.

## Controls

| Action | Keyboard and mouse |
| --- | --- |
| Move | W, A, S, D |
| Jump | Space |
| Attack | Left mouse button |
| Aim | Right mouse button |
| Swap weapon | Tab |
| Chat | Enter |
| Pause | Escape |

## What to look at

- **`Menus`:** connecting, usernames and colors, the lobby browser and the lobby with text chat.
- **`Main.gd`:** spawning a player for every client and removing it when they leave.
- **`Player`:** synchronized movement and animations, and bullets, grenades and coins that spawn for everyone.
- **`Enemies`:** enemies that are controlled by the host.
- **`Box`:** a physics object that every player can push and destroy.

## Credits

The original third-person template is made by [GDQuest](https://github.com/gdquest-demos/godot-4-3d-third-person-controller). We added multiplayer with GD-Sync. GDQuest's code is available under the MIT license and their art under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), so replace the art before you use it in a commercial game.

## License

The GD-Sync plugin and our changes are available under the [BSD 3-Clause License](LICENSE). The hosted GD-Sync service is covered by the [Terms of Service](https://www.gd-sync.com/terms) and [Privacy Policy](https://www.gd-sync.com/privacy-policy).
