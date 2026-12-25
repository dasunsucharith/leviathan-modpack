# Leviathan

![The Leviathan in dark water](images/leviathan.png)

The oceans go deeper now. Every new world has one to three dark trenches in its sea, and in one of them lives a creature
almost 90 blocks long. There is only ever one. Most of the time it leaves you alone. Sometimes it doesn't.

A modpack for **Minecraft 26.3** (Fabric) with everything the Leviathan mod needs, plus better
performance, a zoom key and the **[Complementary Unbound](https://modrinth.com/shader/complementary-unbound)** shader by Complementary Development,
switched on from the first start.

**[Download the latest version](https://github.com/dasunsucharith/leviathan-modpack/releases/latest)**

## Install it to play

1. Download `Leviathan-1.1.0.mrpack`.
2. Open the [Modrinth App](https://modrinth.com/app) and add a new instance from a file. Choose the `.mrpack`.
   Prism Launcher can import it too.
3. Press Play.

Shaders need a decent graphics card. If the game runs slowly, press **K** to switch the shader off and on.
Hold **C** to zoom.

## Install it on a server

Everybody who plays needs the modpack, and so does the server. The server only takes Leviathan and Fabric API from it.

- **Your host can install Modrinth modpacks:** give it the same `.mrpack` file.
- **It can't:** set the server to Fabric for Minecraft 26.3 (Fabric Loader 0.20.1 or newer, Java 25) and put these two files in its `mods` folder:
  - `leviathan-1.0.0.jar` from the release page
  - [Fabric API 0.170.0+26.3](https://modrinth.com/mod/fabric-api/version/0.170.0+26.3)

Then start the server, let your friends install the modpack, and join.

A new world is best. In an old world the trenches go into ocean that nobody has visited yet.

## Finding it

Take a boat out to sea and listen. A deep, slow ticking means it is near. If the ticking gets faster, it is coming closer.

Server operators can type `/leviathan find`, which shows where it lives.

![Its head](images/head.png)

## What's inside

| Mod | Why |
|---|---|
| Leviathan 1.0.0 | the trenches and the creature |
| [Fabric API](https://modrinth.com/mod/fabric-api) | needed by the mod, downloaded from Modrinth when you install the pack |
| [GeckoLib](https://modrinth.com/mod/geckolib) | animations, already inside the Leviathan file (MIT licence) |
| [Sodium](https://modrinth.com/mod/sodium) | better performance (players only) |
| [Iris](https://modrinth.com/mod/iris) | runs the shader (players only) |
| [Complementary Unbound](https://modrinth.com/shader/complementary-unbound) r5.10.1 | the shader, by Complementary Development (players only) |
| [Zoomify](https://modrinth.com/mod/zoomify) | the zoom key (players only) |
| [YetAnotherConfigLib](https://modrinth.com/mod/yacl), [Fabric Language Kotlin](https://modrinth.com/mod/fabric-language-kotlin) | needed by Zoomify (players only) |

Everything except Leviathan is downloaded from Modrinth, unchanged, when you install the pack, and belongs to its own authors.
If something goes wrong with the shader in this pack, report it here, not to them.

Leviathan is by Dasun, all rights reserved. Not an official Minecraft product, and not connected with Mojang or Microsoft.
