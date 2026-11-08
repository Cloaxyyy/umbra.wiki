# Updates

Umbra updates itself from the [GitHub releases](https://github.com/Cloaxyyy/umbra/releases).

## Automatic check

**Check on startup** is on by default. A few seconds after Umbra opens, it asks GitHub whether a newer version exists. If one does, a popup tells you, and an update button shows in the title bar.

Turn this off in **Settings > Updates > Check on startup**.

## Checking by hand

1. Open **Settings > Updates**.
2. Click **Check now**.
3. If a new version is ready, click **Update and restart**.

Umbra downloads the update, shows the progress, installs it and restarts.

## Signed updates

Every update file is signed when a release is built. Before installing, Umbra checks the signature against the public key built into the app. An update that does not match is not installed.

This is separate from Windows code signing. The installer itself is not code signed, see [Installing](Installing#windows-smartscreen).

## Roblox updates

Roblox updates are separate from Umbra updates. When Roblox releases a new build, Umbra downloads it the next time you play. Instances with a pinned build keep their build. See [Instances and tuning](Instances-and-tuning#roblox-build).
