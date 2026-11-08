# Instances and tuning

## What an instance is

An instance is a separate copy of Roblox with its own settings. Each one has:

- A name (1 to 32 characters) and a color.
- Its own FastFlags tuning.
- Its own list of asset mods and an optional custom font.
- Its own [Umbra theme](Umbra-theme) toggles.
- A Roblox build to follow or pin.
- Its own launch count, playtime and session history.

You start with one instance called **Main**. Create more on the **Instances** page with **New**.

Instances share the downloaded Roblox files, so a new instance does not download Roblox again. Before each launch Umbra prepares the instance folder. It only rebuilds it when the build, mods, font or theme changed.

### The default instance

The instance with the star is the default. Website Play buttons and accounts without their own instance use it. Click **Make default** on another instance to change it.

### Which instance a launch uses

See [Accounts and alts](Accounts-and-alts#instance-per-account) for the full order. In short: an instance chosen for that launch, then the game's instance, then the account's instance, then the default.

### Deleting an instance

**Delete instance** removes its flags, mod choices and history. Mods stay in the library. You always need at least one instance, and you must close any Roblox client using it first.

## Tuning

The **Tuning** tab sets FastFlags for the instance.

Since September 2025, Roblox only reads a short allow-list of flags. Every control in Umbra uses a flag from that list. Frame rate is not on the list, so use Roblox's in-game **Settings > Maximum Frame Rate** instead.

### Controls

| Control | Options |
| --- | --- |
| Graphics API | Roblox default, Direct3D 11, Vulkan, OpenGL |
| Lighting quality | Roblox default, Lowest, Low, Medium, High, Max |
| Texture quality | Roblox default, Lowest, Low, Medium, Highest |
| Anti-aliasing | Roblox default, Off, 2x, 4x, 8x |
| Mesh detail distance | Roblox default, Minimum |
| Grass | Roblox default, Still (no sway), Off |
| Voxel lighting | Roblox default, Frozen |
| Sky | Roblox default, Gray |
| DPI scaling | Roblox default, Off |
| Alt+Enter fullscreen | Roblox default, On |

A control shows **Custom** when the raw flags do not match one of its options.

### Presets

| Preset | What it sets |
| --- | --- |
| Roblox default | Clears every tuning flag. |
| Potato | Lowest lighting and textures, anti-aliasing off, minimum mesh detail, grass off, frozen voxel lighting, gray sky. |
| Quality | Max lighting, highest textures, 4x anti-aliasing. |

### The allow-list

When Umbra opens, it downloads the current allow-list from the repo:

```
https://raw.githubusercontent.com/Cloaxyyy/umbra/main/flags/allowlist.json
```

If that download fails, Umbra uses the list built into the app.

### All flags (advanced)

The text box under the controls holds every flag for the instance as JSON. Edit it and click **Save flags**. Values must be text, numbers or true/false.

If a flag is not on the allow-list, Umbra lists it under "Roblox ignores these flags". Click **Remove ignored** to clear them.

Umbra writes the flags to `ClientSettings/ClientAppSettings.json` inside the instance folder every time it launches.

## Roblox build

On the **General** tab, under **Roblox build**:

- **Follow latest** uses the newest Roblox build. This is the default.
- **Pin a build** keeps one build, for example when a Roblox update breaks something. Type a build ID like `version-0123456789abcdef` and click **Use this build**, or click **Pin current latest**.

Roblox removes old builds after a while, so a pin does not last forever. If Umbra cannot download a pinned build, switch back to **Follow latest**.

## Mods

The **Mods** tab replaces Roblox's textures, sounds, cursors and fonts. Mods cannot change the game program or add scripts.

### Importing

Click **Import ZIP** or **Import folder**, or drop a `.zip` or folder onto the tab. Imported mods go into a shared library. Tick a mod to turn it on for this instance.

### Accepted format

A mod must contain at least one of these folders, at any depth:

```
content/
PlatformContent/
ExtraContent/
```

How files are mapped:

- Everything before the first of those folders is dropped. So `MyMod/Content/textures/a.png` becomes `content/textures/a.png`.
- Folder names are matched without caring about upper or lower case.
- Files outside those folders, like a `readme.txt`, are skipped.
- Program and script files are skipped: `.exe`, `.dll`, `.bat`, `.cmd`, `.com`, `.ps1`, `.vbs`, `.js`, `.msi`, `.scr`, `.lnk`, `.sys`.
- Paths with `..`, `.` or a drive letter are skipped.
- A mod can be up to 2 GB.
- If nothing usable is left, the import fails with "No Roblox asset files found."

### Order

When two mods change the same file, the top one wins. Use the up and down arrows to change the order. Turned-off mods show a trash button to delete them from the library. Deleting a mod removes it from every instance.

## Custom font

Under **Custom font**, click **Choose font…** and pick a `.ttf` or `.otf` file. It replaces the font Roblox uses for all in-game text. **Reset** goes back to Roblox's font.

## Activity

- The **General** tab shows launches, playtime, last played and how many accounts use the instance.
- The **Activity** tab lists the last 30 sessions with how long each lasted. Sessions where Roblox closed with an error are marked **Crashed**.

## When changes apply

Roblox reads flags, mods, fonts and theme when it starts. Changes apply the next time a client starts with that instance. Changing the build, mods, font or theme rebuilds the instance folder, so close the Roblox windows using it first.
