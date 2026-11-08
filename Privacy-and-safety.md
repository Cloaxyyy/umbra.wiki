# Privacy and safety

## What Umbra stores on your PC

Everything Umbra saves is in one folder:

```
%LOCALAPPDATA%\Umbra
```

| File or folder | What is in it |
| --- | --- |
| `settings.json` | Your Umbra settings. |
| `accounts.json` | Saved accounts: user ID, username, display name, chosen instance, and the Roblox session encrypted with Windows DPAPI. |
| `profiles.json` | Your instances: flags, mod choices, font, theme toggles, playtime, session history, and which game uses which instance. |
| `presets.json` | Launch presets. |
| `favorites.json` | Favorite games. |
| `history.json` | Games you played, read from Roblox's log files. Used for **Jump back in** on the Launchpad. |
| `Versions\` | Roblox builds downloaded from Roblox. |
| `Downloads\` | Cached Roblox packages. |
| `Instances\` | One folder per instance, built from a Roblox build plus that instance's mods, font and theme. |
| `Mods\` | Your mod library, with `mods.json` and one folder per mod. |
| `Fonts\` | Custom fonts you picked. |

Older versions of Umbra used a `flags.json`. Umbra reads it once to set up the first instance if `profiles.json` does not exist.

The active account, the hidden setup checklist and the recent servers list are kept in the Umbra window's own storage.

### Other places Umbra reads or writes

- `%LOCALAPPDATA%\Roblox\logs`: Umbra reads Roblox's log files to know which game and server each client is in. It does not change them.
- The Windows registry, only when you turn these on:
  - **Website Play button** registers Umbra for `roblox-player:` and `roblox:` links under your user.
  - **Start with Windows** adds an `Umbra` entry to your user's startup list.

## What Umbra connects to

| Service | When |
| --- | --- |
| Roblox (`roblox.com`, its API subdomains and `setup.rbxcdn.com`) | Downloading Roblox, logging in, launching, games, servers, friends, catalog, avatar and trades. Images also load from Roblox's image servers. |
| GitHub (`github.com`, `raw.githubusercontent.com`) | Checking for and downloading Umbra updates, and fetching the flag allow-list. |
| Rolimons (`api.rolimons.com`) | Item values on the Trades page and for limited items in the Catalog. |
| ipinfo.io | Only when **Show server location** is on. It receives the server's IP address and sees your IP address. |
| Google Fonts (`fonts.googleapis.com`) | Loading the fonts Umbra's own window uses. |
| Discord | Only the Discord app on your own PC, through its local connection, when **Discord status** is on. |

Your account sessions are only sent to Roblox.

## What Umbra does not do

- It does not inject code into Roblox or change the Roblox program. It starts Roblox's own `RobloxPlayerBeta.exe` from Roblox's own packages.
- Mods only replace asset files like textures, sounds and fonts. Program and script files in a mod are skipped.
- Tuning flags go into `ClientAppSettings.json`, the settings file Roblox itself reads.
- The overlay is a separate Umbra window drawn on top of Roblox.
- It never sees your Roblox password. You type it into Roblox's own login page.
- It does not buy items or accept trades. Those happen on roblox.com.

## A plain risk note

Umbra is a third-party tool. It is not made by or affiliated with Roblox Corporation. Using third-party launchers, mods or FastFlags is at your own risk. Read Roblox's Terms of Use and decide for yourself.

Anyone who can sign in to your Windows user can use the accounts saved in Umbra. Keep your Windows account protected.
