# Accounts and alts

The **Accounts** page holds your main and your alts. Each saved account can launch its own Roblox window.

## Adding an account

1. Open **Accounts** and click **Add account**.
2. A private window opens on Roblox's own login page.
3. Log in as usual. The window closes by itself once you are in.

Your password is typed into Roblox's page. Umbra never sees or saves it. If you close the login window before you finish, Umbra shows "Login cancelled."

Adding an account you already have replaces its saved session and keeps its instance choice.

## How sessions are stored

- After you log in, Umbra reads the Roblox session cookie from the login window and checks it with Roblox.
- The session is encrypted with Windows DPAPI before it is written to `accounts.json` in the data folder.
- DPAPI ties the encryption to your Windows user. A copy of `accounts.json` will not work on another PC or for another Windows user.
- Every launch asks Roblox for a fresh one-time launch ticket.

To remove an account, click **Remove…** on its card and confirm.

## Active account

One account is the active account. It is used for the Launchpad Play button, the quick Play buttons on game tiles, friend lists and friend alerts. Click **Make active** on a card, or pick an account from the account menu in the title bar.

## Running several accounts at once

**Multiple instances** in [Settings](Settings) is on by default. It lets more than one Roblox client run at the same time. If it is off and you pick more than one account, Umbra asks you to turn it on.

When Umbra launches several accounts, it starts them one after another with a short pause between each.

## Join together

1. Tick the checkbox on each account card you want to use.
2. Under **Join together**, pick a mode:
   - **Game or server**: paste a game link or place ID. Add a server ID if you want one exact server.
   - **Follow a player**: type a Roblox username to join the server that player is in.
3. Click **Join with N accounts**.

The game link can also be a private server link that contains `privateServerLinkCode`. See [Discover, games and servers](Discover-games-and-servers#private-servers).

## Launch presets

A preset saves a group of accounts and a target so you can launch them again in one click.

1. Set up **Join together** as above.
2. Click **Save as preset**.
3. Give it a name of 1 to 40 characters.
4. Pick an **Instance**, or leave it on **Each account's own**.
5. Click **Save preset**.

Presets appear under **Launch presets** with a **Launch** button.

## Instance per account

Each account card has an **Instance** picker. Choose the instance that account should use, or leave it on **Default**. See [Instances and tuning](Instances-and-tuning).

When Umbra starts a client, it picks the instance in this order:

1. An instance chosen for this launch, such as a preset's instance or the Play button on the Instances page.
2. The instance set for that game on its game page.
3. The account's own instance.
4. The default instance.

## Running now

The **Running now** list shows every Roblox client Umbra started. For a client that is in a game you get **Rejoin** (same server) and **Hop** (a different server of the same game). **Close** ends that client.
