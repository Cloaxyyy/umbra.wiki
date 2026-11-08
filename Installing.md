# Installing

## Requirements

- Windows 10 or Windows 11, 64-bit.
- An internet connection. Umbra downloads Roblox itself.

## Install

1. Open the [latest release](https://github.com/Cloaxyyy/umbra/releases/latest).
2. Download the file that ends in `x64-setup.exe`.
3. Run it. The installer is for your Windows user only, so it does not ask for admin rights.

### Windows SmartScreen

The installer is not code signed, so Windows may show "Windows protected your PC".

1. Click **More info**.
2. Click **Run anyway**.

Only do this for a file you downloaded from the official releases page above.

## First run

The Launchpad shows a **Get set up** checklist:

| Step | What it does |
| --- | --- |
| Install Roblox into Umbra | Downloads the current Roblox build from Roblox's own servers into Umbra's data folder. |
| Add your Roblox account | Opens the Roblox login page. See [Accounts and alts](Accounts-and-alts). |
| Open roblox.com Play buttons in Umbra | Makes Umbra the launcher that roblox.com opens. See [Settings](Settings). |
| Star a game you play often | Adds a game to your favorites. |

You can also press **Install & play** on the Launchpad. Umbra installs Roblox first, then starts it.

How the install works:

- Umbra asks Roblox which build is current, then downloads each package from `setup.rbxcdn.com`.
- Each download is checked against its MD5 hash before it is unpacked.
- Builds go into Umbra's own folder. Your normal Roblox install is left alone.
- When Roblox releases a new build, Umbra downloads it the next time you play. Old builds are removed unless an instance has pinned them.

## Where Umbra keeps its data

Everything lives in one folder:

```
%LOCALAPPDATA%\Umbra
```

You can open it from **Settings > Roblox > Data folder > Open folder**. See [Privacy and safety](Privacy-and-safety) for what is inside.

## Uninstalling

1. If you turned on **Start with Windows**, turn it off in Settings first. This removes Umbra from your startup list.
2. Open Windows **Settings > Apps > Installed apps**, find **Umbra** and choose **Uninstall**.
3. To also remove your accounts, instances, mods and downloaded Roblox builds, delete the `%LOCALAPPDATA%\Umbra` folder.

If you made Umbra the website Play button, roblox.com keeps pointing at Umbra after you uninstall. Run the Roblox installer or your other launcher again so it takes the Play button back.
