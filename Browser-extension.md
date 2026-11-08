# Browser extension

The Umbra extension adds custom themes and extra tools to roblox.com, and connects to the Umbra app so you can launch games with any of your accounts from the website.

## What it adds

- **Themes.** Eight built-in themes and an editor for your own colors, background image, font and corner roundness. Themes can be shared as codes.
- **The Umbra drawer.** A tab on the right edge of roblox.com, opened with **Alt+U**:
  - On a game page: stats, your playtime, Play with any account, private server links and a server browser sorted by players, ping or fps.
  - On a profile: account age, Rolimons value, mutual friends and a Join button.
  - On an item page: Rolimons value, RAP, demand and trend.
  - Anywhere else: friends who are playing, with a Join button.
- **Quick search.** Press **Ctrl+K** on roblox.com to find games, players and pages.

## Install in Chrome, Edge, Brave or Opera

1. Open the [latest release](https://github.com/Cloaxyyy/umbra/releases/latest) and download the file ending in `-chrome.zip`.
2. Unzip it into a folder you will keep, for example `Documents\Umbra extension`. The extension runs from this folder, so don't delete it.
3. Open the extensions page:
   - Chrome, Brave or Opera: `chrome://extensions`
   - Edge: `edge://extensions`
4. Turn on **Developer mode**.
5. Click **Load unpacked** and pick the folder from step 2.
6. Pin the Umbra icon from the puzzle piece menu so it's easy to reach.

### Updating

1. Download the new `-chrome.zip` from the latest release.
2. Replace the files in your Umbra extension folder with the new ones.
3. On the extensions page, click the reload button on Umbra.

Your themes and your connection to the Umbra app are kept, because the extension keeps the same identity on every install.

## Install in Firefox

Firefox only keeps extensions that Mozilla has signed. Until a signed version is published, you can try the extension like this:

1. Download the file ending in `-firefox.zip` from the latest release.
2. Open `about:debugging`, then **This Firefox**.
3. Click **Load Temporary Add-on** and pick the zip.

Firefox removes temporary add-ons when it closes, so you repeat these steps each time. Firefox 140 or newer is needed.

## Connect it to the Umbra app

1. Open the Umbra app. Version 0.9.0 or newer is needed.
2. On roblox.com, open the drawer with **Alt+U**, or click the Umbra icon in your toolbar.
3. Click **Connect**.
4. Umbra comes to the front and asks whether to allow the extension. Click **Allow**.

Once connected, Play and Join buttons on roblox.com use the accounts you tick under **Play as**, and you can rejoin, hop or close running clients from the drawer or the toolbar popup.

The connection only works on your own PC, and only after you allow it. The extension never receives your Roblox sessions. To disconnect, use **Settings > Browser extension** in Umbra, or **Disconnect** in the extension's settings.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| "Umbra isn't running" | Open the Umbra app, then click **Check again** in the extension. |
| "The extension connection is off" | In Umbra, turn on **Settings > Browser extension > Allow the Umbra extension**. |
| Connect does nothing | Look for the Allow dialog in the Umbra window. It waits 90 seconds. |
| Joins open the normal Roblox launcher | The extension isn't connected, or no account is ticked under **Play as**. |
| The theme looks wrong on a page | Pick **Roblox default** in the extension popup and tell us which page it was by [opening an issue](https://github.com/Cloaxyyy/umbra/issues). |
