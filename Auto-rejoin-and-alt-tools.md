# Auto-rejoin and alt tools

Tools for running several Roblox clients at once and keeping them in game.

## Auto-rejoin

When a client gets kicked, loses its connection or crashes, Umbra can put that account straight back into the game.

Turn it on per account:
- On the **Accounts** page, flip **Auto-rejoin** on the account's card.
- In the [In-game overlay](In-game-overlay), flip **Auto-rejoin** on the **Now** tab.

How it decides where to go:
1. If the account was launched with a private server link, it rejoins that private server.
2. Otherwise the first try goes back to the same server, and later tries join any server of the same game.

It leaves the client alone when you left on purpose, for example with the in-game Leave button, or when the same account was opened somewhere else. After 5 tries within 15 minutes it pauses and tells you, so a broken game can't loop forever.

## Recent disconnects

The **Accounts** page lists the last disconnects with the reason Roblox gave, such as an idle kick or a lost connection, and what Umbra did about it. If auto-rejoin is off, Umbra still tells you when a client drops, with a **Rejoin** button.

## Window tools

| Tool | Where | What it does |
| --- | --- | --- |
| Name Roblox windows after accounts | **Settings > While you play** | Each Roblox window title shows which account it is. Off by default. |
| Arrange windows | **Accounts > Running now** | Tiles every running Roblox window in a grid on your main screen. |
| Free memory | **Accounts > Running now**, overlay **Now** tab | Releases memory a client isn't using. The running list shows each client's memory use. |
| Mute | **Accounts > Running now**, overlay **Now** tab | Mutes or unmutes one Roblox client. Other clients keep their sound. |
| Only hear the Roblox window you're using | **Settings > While you play** | Mutes every client except the one in front. When you switch to another app, the last one you used stays audible. Off by default. |
| Free memory from background clients | **Settings > While you play** | Every two minutes, frees memory from clients set to Low or Idle priority. Off by default. |

## Scheduled presets

Each launch preset on the **Accounts** page has a time box. Set a time and the preset starts every day at that time, as long as Umbra is open, even in the tray. Clear the box to stop it.
