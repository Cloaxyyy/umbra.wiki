# Troubleshooting and FAQ

## Common messages

### "Close the Roblox clients using "Name" first, then try again."

Umbra needs to rebuild that instance's folder, but a Roblox client is still using it. This happens after you change the build, mods, font or theme.

1. Close every Roblox window that uses that instance.
2. Launch again.

"Close the Roblox clients using this instance first." means the same thing when you try to delete an instance.

### "This account's login expired. Remove it and add it again."

The saved Roblox session is no longer valid, for example after you logged out everywhere or changed your password.

1. Open **Accounts**.
2. Click **Add account** and log in with that account again. This replaces the old session.

If that does not help, remove the account first, then add it again.

### "Windows could not decrypt the account. Log in again." or "Saved account is corrupted. Log in again."

Saved sessions only work for the Windows user that saved them. This happens if `accounts.json` came from another PC or user, or the file was damaged. Add the account again.

### "Login cancelled."

The login window was closed before you finished logging in. Click **Add account** to try again.

### "The login window is already open."

A login window is already waiting. Finish logging in there, or close it and try again.

### "Couldn't use ... as the overlay hotkey. Another app may already use it."

Another program has that key combination. Pick a different one in **Settings > In-game overlay > Hotkey**. Your old hotkey stays until a new one works.

### "Umbra can't use ... as a hotkey."

The combination is not one Umbra understands. Use **Change** and press the keys again instead of typing them.

### "Paste a private server link with privateServerLinkCode in it."

Only links that contain `privateServerLinkCode` work. Open a `roblox.com/share` link in your browser first, then copy the address it ends up on.

### "This client was started without a saved account, so Umbra can't move it."

Rejoin, hop and moving to a friend need a client started from a saved account. Clients started from the website Play button or without an account cannot be moved. Launch from an account instead.

### "This client isn't in a game yet."

Umbra has not seen the client join a game. Wait until you are in the game, then try again.

### "There are no other open servers right now."

Server hop found no other public server with free slots.

### "Couldn't get pinned build ..."

Roblox removed the build that instance is pinned to. Open the instance and choose **Follow latest**.

### "Could not get Roblox version info" or "Download of ... failed"

Umbra could not reach Roblox's servers. Check your internet connection, firewall or VPN, then try again.

### "No Roblox asset files found."

The mod has no `content/`, `PlatformContent/` or `ExtraContent/` folder. See [Instances and tuning](Instances-and-tuning#accepted-format).

### "That isn't a ZIP file Umbra can read."

The file is not a normal ZIP. Unpack it with another tool and use **Import folder**.

### "Pick a .ttf or .otf font file." or "That file isn't a valid font."

Custom fonts must be real TrueType or OpenType files.

### "Roblox is limiting catalog searches" or "Roblox is limiting player searches"

Roblox is rate limiting. Wait a few seconds and search again.

### "This account's inventory is private."

The Trades collection cannot load an inventory that is set to private on Roblox.

## Discord status does not show

See the status table on [Discord rich presence](Discord-rich-presence#turning-it-on). The Discord desktop app must be running, and the Application ID must be your own.

## FAQ

### Does Umbra change my normal Roblox install?

No. Umbra downloads its own copy of Roblox into `%LOCALAPPDATA%\Umbra`.

### The overlay does not open over Roblox.

Roblox must be windowed or borderless fullscreen. Check that **Overlay hotkey** is on in Settings, and that the client was started from Umbra.

### Why does a tuning change not do anything?

Roblox only reads flags on its allow-list, and only when it starts. Rejoin after changing flags. Flags listed under "Roblox ignores these flags" have no effect.

### How do I set a frame rate cap?

Frame rate flags are not on Roblox's allow-list. Use Roblox's in-game **Settings > Maximum Frame Rate**.

### Only one Roblox opens when I launch several accounts.

Turn on **Settings > Launching > Multiple instances**.

### Where are my files?

In `%LOCALAPPDATA%\Umbra`. See [Privacy and safety](Privacy-and-safety).
