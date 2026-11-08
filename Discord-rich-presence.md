# Discord rich presence

Umbra can show the game you are in on your Discord profile while the Discord desktop app is open. It is off by default.

Umbra talks to the Discord app on your PC through its local connection. It does not log in to Discord.

## What you need

Discord status needs your own Discord application ID. Discord shows the application's name as "Playing ...", so name it **Umbra**.

## Turning it on

1. In Umbra, open **Settings > While you play** and turn on **Discord status**.
2. In your browser, open `discord.com/developers/applications` and choose **New Application**.
3. Name it **Umbra** and create it.
4. On its **General Information** page, copy the **Application ID**.
5. Back in Umbra, paste it into **Discord application ID**.
6. Make sure the Discord app is running.

The status line under the ID tells you how it is going:

| Status | Meaning |
| --- | --- |
| Connected, showing your game | Your game is on your Discord profile. |
| Connected, waiting for a game | Connected. Nothing shows until a client joins a game. |
| Discord isn't running. | Start the Discord desktop app. |
| Discord refused the application id | Check that you pasted the right Application ID. |
| Lost the connection to Discord. | Discord closed or restarted. Umbra tries again by itself. |

## What your status shows

- "Playing" and the game name, with the game icon.
- How long you have been in the game.
- "Server in" and a city, if **Show server location** is on.
- A **View game** button that opens the game on roblox.com.

Umbra shows the game of the most recent client that you started from a saved account.

## Join button

**Join button** is off by default. When it is on, your status gets a **Join server** button. It opens a roblox.com link to your exact server.

Anyone who can see your Discord profile could use it to join your server.
