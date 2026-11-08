# In-game overlay

The overlay is a small Umbra panel that opens on top of Roblox. It is a separate Umbra window, so it never touches the game itself.

## Opening it

- The default hotkey is **Ctrl+Shift+U**.
- Roblox must be windowed or borderless fullscreen, which is Roblox's default.
- It only controls Roblox clients that Umbra started.

Press the hotkey or **Esc** to close it and go back to the game. It also hides when you click away from it.

If you run more than one client, the overlay controls the one in front. Use the picker at the top to switch to another client.

## Changing the hotkey

1. Open **Settings > In-game overlay**.
2. Next to **Hotkey**, click **Change**.
3. Press the new key combination. Press **Esc** to cancel.

Rules for the hotkey:

- It needs **Ctrl**, **Alt** or **Shift**, so it does not fire while you type in game. F1 to F24 work on their own.
- The main key can be a letter, a number, F1 to F24, the backquote key, Space, Insert, Home, End, Page Up, Page Down or Pause.
- If another app already uses the combination, Umbra shows an error and keeps your old hotkey.

To turn the overlay off, switch off **Overlay hotkey** in the same section.

## Tabs

### Now

| Action | What it does |
| --- | --- |
| Rejoin server | Closes the client and joins the same server again. |
| Server hop | Closes the client and joins a random open server of the same game. |
| Copy server ID | Copies the current server ID. |
| Copy invite link | Copies a roblox.com link that opens this exact server. |
| Favorite game | Adds the game to your favorites, or removes it. |
| Open Umbra | Brings the main Umbra window to the front. |
| CPU priority | Sets the client to Normal, Low or Idle. Lower it on alts so your main stays smooth. |
| Close this client | Closes that Roblox client after you confirm. |

Rejoin, hop and moving to another server need a client started from a saved account. A client started without one, for example from the website Play button, cannot be moved.

### Friends

Lists friends of this client's account who are in a game. **Join** moves this client to that friend's server.

### Alts

Lists your other saved accounts. **Join here** launches that account into this exact server in its own Roblox window.

### Tuning

The same tuning controls, presets and [Umbra theme](Umbra-theme) toggles as the Instances page. Changes are saved to the client's instance, so every client using that instance gets them.

## What applies live and what needs a rejoin

| Change | When it applies |
| --- | --- |
| CPU priority | Right away. |
| Tuning flags and presets | After you rejoin. |
| Umbra theme | After you rejoin. |

Click **Apply and rejoin** on the Tuning tab to restart the client in the same server with the new settings.

## Optional extras

These show on the **Now** tab. Turn them on in **Settings > In-game overlay**.

| Extra | Default | What it shows |
| --- | --- | --- |
| Friends in your server | Off | Friends who are in the same server as you. |
| Recent servers | Off | The last servers you were in, with **Go back** to return after a hop. |
| Server address | Off | The server's IP address with a copy button. |

If **Show server location** is on in Settings, the overlay also shows which city the server is in.
