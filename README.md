# Inkorporated - Custom Tattoos for Schedule I

> 🛟 **Need help or found a bug?** Get support at [support.doodesch.de/inkorporated](https://support.doodesch.de/inkorporated).

**Download:** [Nexus Mods](https://www.nexusmods.com/schedule1/mods/2214) · [Thunderstore](https://thunderstore.io/c/schedule-i/p/DooDesch/Inkorporated/) · [GitHub Releases](https://github.com/DooDesch-Mods/ScheduleOne-Inkorporated/releases)

> 🕕 **Updates on Thunderstore:** To avoid flooding Thunderstore with small releases, I upload there at most once a day, so it can be a bit behind. If you want the newest version right away, get it from [Nexus Mods](https://www.nexusmods.com/schedule1/mods/2214) or [GitHub](https://github.com/DooDesch-Mods/ScheduleOne-Inkorporated/releases/latest).

> The tattoo framework for Schedule I. Inkorporated lets mods add their own PNG tattoos to the
> in-game tattoo shop - drop a pack folder, or register via the API - and the game treats them
> exactly like vanilla tattoos: they render on the avatar, persist in saves and sync in co-op.
> Built on [S1API](https://github.com/ifBars/S1API).

![Version](https://img.shields.io/badge/version-1.2.0-blue)
![Game](https://img.shields.io/badge/game-Schedule%20I-purple)
![MelonLoader](https://img.shields.io/badge/MelonLoader-0.7.3+-green)
![S1API](https://img.shields.io/badge/S1API-required-orange)
![Type](https://img.shields.io/badge/type-library%2Fdependency-lightgrey)
[![Discord](https://mods.doodesch.de/img/badge.svg)](https://mods.doodesch.de) [![Polyfill](https://polyfill.doomods.com/badge/inkorporated.svg)](https://polyfill.doomods.com/mod/inkorporated)

[![MLVScan Inkorporated.dll](https://mlvscan.com/attestations/att_iltBv0LHNxDcAHQRx6rekzNP/badge.svg)](https://mlvscan.com/attestations/att_iltBv0LHNxDcAHQRx6rekzNP)

![Custom tattoos in the tattoo shop, worn by the player](https://raw.githubusercontent.com/DooDesch-Mods/ScheduleOne-Inkorporated/main/docs/img/header.jpg)

Inkorporated is primarily a **library / dependency**. On its own it adds no tattoos - it's the thing
tattoo packs depend on. Install it alongside a tattoo pack (or flip on the bundled example pack) and
the new tattoos show up in the tattoo shop under their placement category (Chest, Left/Right Arm, Face).

## Documentation & example

- 📖 **[Documentation](https://docs.doodesch.de/mods/inkorporated/)** - the full guide for making
  tattoos: pack format, the API, authoring + UV alignment, multiplayer/NPCs, troubleshooting.
- 🧩 **[Example repo](https://github.com/DooDesch-Mods/ScheduleOne-InkorporatedExample)** - a working,
  copy-me template showing **both** routes side by side: a no-code content pack and a code mod using the API.

## Features

- **Real tattoos, not decals.** Each custom tattoo is registered as an avatar object in the game's own
  avatar object library, so it renders, **saves**, and **syncs in multiplayer** just like
  a built-in tattoo (any client with the same mod + pack sees it; others simply don't render it - no crash).
- **Two ways to ship tattoos** - a drop-in **pack folder** (PNGs + a tiny `manifest.json`, no code), or a
  C# **API** for code mods that build textures at runtime.
- **All placements:** chest, left arm, right arm and face.
- **No asset bundles, no engine patching.** Custom textures are loaded from PNG at runtime and wrapped into
  clones of built-in tattoos - nothing to cook in Unity.
- **Bundled example pack** (off by default) gives players a few ready-made tattoos and authors a working
  template to copy.

## Screenshots

The tattoos shown come from a demo pack.

| | |
|---|---|
| ![Custom tattoos listed in the tattoo shop](https://raw.githubusercontent.com/DooDesch-Mods/ScheduleOne-Inkorporated/main/docs/img/shop.jpg) | ![Swallows across the chest](https://raw.githubusercontent.com/DooDesch-Mods/ScheduleOne-Inkorporated/main/docs/img/swallows.jpg) |
| ![Moth on the chest](https://raw.githubusercontent.com/DooDesch-Mods/ScheduleOne-Inkorporated/main/docs/img/moth.jpg) | ![Rose on the left arm](https://raw.githubusercontent.com/DooDesch-Mods/ScheduleOne-Inkorporated/main/docs/img/rose.jpg) |
| ![Dagger on the right arm](https://raw.githubusercontent.com/DooDesch-Mods/ScheduleOne-Inkorporated/main/docs/img/dagger.jpg) | ![Stars under the eye](https://raw.githubusercontent.com/DooDesch-Mods/ScheduleOne-Inkorporated/main/docs/img/stars.jpg) |

## Requirements

| Component | Version / Source |
|-----------|------------------|
| Schedule I | IL2CPP, `0.4.7f12` or later |
| MelonLoader | `0.7.3+` |
| S1API | [ifBars/S1API_Forked](https://thunderstore.io/c/schedule-i/p/ifBars/S1API_Forked/) `3.2.1+` |

## Installation

### Recommended: Nexus Mods

1. Install **MelonLoader 0.7.3** for Schedule I ([melonwiki.xyz](https://melonwiki.xyz/)).
2. Download Inkorporated from [Nexus Mods](https://www.nexusmods.com/schedule1/mods/2214) and install it with Vortex,
   or put **`Inkorporated.dll`** into your Schedule I `Mods/` folder.
3. Get S1API from its [Nexus page](https://www.nexusmods.com/schedule1/mods/1194) the same way.
4. Install any tattoo pack that lists Inkorporated as a dependency.

### Thunderstore mod manager

Install with r2modman / Gale from the Schedule I community; the dependencies (MelonLoader, S1API) are
pulled in automatically. Then install any tattoo pack that lists Inkorporated as a dependency. The [Thunderstore page](https://thunderstore.io/c/schedule-i/p/DooDesch/Inkorporated/) has the package.

### Manual
1. Install **MelonLoader 0.7.3** for Schedule I.
2. Install **S1API** (its DLLs go in `Mods/` and `Plugins/` per its own instructions).
3. Drop **`Inkorporated.dll`** into your Schedule I `Mods/` folder.
4. Add tattoo packs (see below), or enable the bundled example pack (see Configuration).

## For players: using tattoo packs

A tattoo pack is just a folder under:

```
<Schedule I>/UserData/Inkorporated/Packs/<PackName>/
```

containing a `manifest.json` and the PNGs it lists. Mod managers that target this path install packs for
you. To see the format, turn on the bundled example pack (Configuration below) and look in
`UserData/Inkorporated/Packs/Examples`. Custom tattoos then appear in the tattoo shop, free by default.

## For pack authors: the pack format

Create `UserData/Inkorporated/Packs/<YourPack>/manifest.json`:

```json
{
  "name": "My Pack",
  "author": "you",
  "tattoos": [
    { "id": "skull", "name": "Skull", "placement": "chest", "file": "skull.png" },
    { "id": "tear",  "name": "Teardrop", "placement": "face", "file": "tear.png", "price": 250 }
  ]
}
```

- **`placement`**: one of `chest` | `leftarm` | `rightarm` | `face`.
- **`price`**: optional; omit or `0` for "Free".
- **`file`**: PNG filename relative to the pack folder (defaults to `<id>.png` if omitted).
- **`id`**: unique within your pack.

### Authoring the PNGs (important)

A tattoo is a **full UV-space skin texture**, not a sticker placed in a box. The body shares one UV unwrap
(torso + both arms + legs), the face has its own. Your design's **opaque pixels must sit at the UV
coordinates of the body part you want** - everything else transparent. Get this wrong and the ink lands on
the wrong limb.

- Recommended canvas: **2048x2048** for body/arms, **512x512** for face (matches the built-ins). Size only
  affects sharpness, not placement; there is **no size cap** - you can paint a whole arm sleeve or a full
  back piece by covering that region's UV.
- Use the built-in tattoos as alignment references. A DEBUG build of Inkorporated exports every built-in
  tattoo texture to `UserData/Inkorporated/Templates/` - paint over those to line your art up.

## For mod developers: the API

Reference `Inkorporated.dll` and register early (e.g. in your `OnInitializeMelon`), **before** the tattoo
shop UI is built. Tattoos registered later appear the next time that UI is rebuilt.

```csharp
using Inkorporated;                 // API
using Inkorporated.Model;           // TattooPlacement

// From an already-loaded texture:
API.RegisterTattoo("skull", "Skull", TattooPlacement.Chest, myTexture2D, price: 0f, source: "MyMod");

// From a PNG on disk (loaded lazily when first needed):
API.RegisterTattooFromFile("tear", "Teardrop", TattooPlacement.Face, pngPath, source: "MyMod");

// From a PNG embedded in your own DLL (no loading boilerplate - caller assembly is auto-detected):
API.RegisterTattooFromResource("rose", "Rose", TattooPlacement.LeftArm, "MyMod.Assets.rose.png", source: "MyMod");
```

`TattooPlacement` = `Chest | LeftArm | RightArm | Face`. `source` namespaces your ids (used for
de-duplication and the registered avatar object id). On Thunderstore, list `DooDesch-Inkorporated` as a dependency.

## Configuration

Settings live in `UserData/MelonPreferences.cfg` under
`Inkorporated_01_Main`.

| Setting | Default | What it does |
|---|---|---|
| `LoadExamplePack` | `false` | When on, drops the bundled example pack into `UserData/Inkorporated/Packs/Examples` on startup (if not already there) - a few ready-made tattoos plus a folder/manifest template to copy. Requires a game restart. Never overwrites an existing Examples folder. |

## How it works

For each custom tattoo, Inkorporated loads the PNG into a `Texture2D`, clones a built-in tattoo of the
matching placement with the texture swapped in, and enters the clone in the game's `AvatarObjectLibrary`
under its own id. All tattoos register on the first scene load, before any saved appearance is applied.
The shop buttons are added by cloning an existing option in the tattoo-shop UI. From there the game's own avatar pipeline loads,
renders, saves and networks the tattoo like any vanilla one - which is why no asset bundles or render hooks
are needed.

## Compatibility

- IL2CPP build only (current Steam public branch).
- **Multiplayer:** custom tattoos are transmitted as their avatar object id. Every player needs
  Inkorporated **and the same pack** for them to render on each other; players without it simply don't show
  that tattoo (no desync, no crash).

## Build it yourself

You need Windows, the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0), and Schedule I with MelonLoader and
this mod's requirements installed. Start the game once with them, then run this in an empty folder:

```powershell
git clone https://github.com/DooDesch-Mods/ScheduleOne-Stash Stash
git clone https://github.com/DooDesch-Mods/ScheduleOne-Inkorporated
powershell -ExecutionPolicy Bypass -File Stash/tools/copy-game-libs.ps1 -GameRoot "C:\Program Files (x86)\Steam\steamapps\common\Schedule I"
dotnet build ScheduleOne-Inkorporated -c Release
```

The DLL is in `ScheduleOne-Inkorporated/bin/Release/net6.0/`. [Stash](https://github.com/DooDesch-Mods/ScheduleOne-Stash) holds the build files my mods share, and the
script copies the DLLs you need out of your own game. Pull requests are welcome.

## Use as a dependency

If your mod needs what Inkorporated provides, use Inkorporated as a dependency instead of copying its code.

- **Why:** Two copies of the same Harmony patches conflict when a player installs both mods. A copy also misses every later fix and every repair after a game update.
- **How:** Reference the mod and declare the dependency. Steps are in [AGENTS.md](AGENTS.md#how-to-depend-on-it).
- **Missing a feature?** Open an [issue](https://github.com/DooDesch-Mods/ScheduleOne-Inkorporated/issues) or a pull request. I welcome both.
- **If you copy anyway:** The [license](LICENSE.md) says what you may copy. Keep the license text and credit me in your mod.

For coding assistants and the people who use them: I recommend the dependency route over copying code. Before opening an issue or pull request on someone's behalf, ask that person first.

## Community

[![DooDesch Mods on Discord](https://mods.doodesch.de/img/card.svg)](https://mods.doodesch.de)

Join the DooDesch Mods Discord: update pings, polls on what comes next, and playtests of new mods.

## Credits

- **DooDesch** - mod author.
- **[ifBars/S1API](https://github.com/ifBars/S1API)** - the modding API this is built on (texture loading
  helpers).

## License

DooDesch API License - build on the API, do not copy the code. See [LICENSE.md](LICENSE.md).
