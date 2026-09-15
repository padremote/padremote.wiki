Download PadRemote, drag it into Applications, and your phone is a trackpad a few minutes later. No Rust, no Node, no terminal.

<p>
  <a href="https://github.com/padremote/padremote/releases/latest/download/PadRemote.dmg"><b>⬇ Download PadRemote.dmg</b></a>
  &nbsp;·&nbsp; macOS 13 or later · Apple Silicon and Intel ·
  <a href="https://github.com/padremote/padremote/releases">all versions</a>
</p>

You need a Mac and a phone on the **same Wi-Fi**. Nothing is installed on the phone.

---

## 1. Drag it into Applications

1. Open **PadRemote.dmg** from your Downloads folder.
2. In the window that appears, drag **PadRemote** onto the **Applications** folder next to it.
3. Eject the disk image (the ⏏ next to *PadRemote* in Finder's sidebar). You can delete the `.dmg` afterwards.

Open PadRemote from **Applications**, not from the disk image window. Run from the disk image, macOS starts it from a temporary read-only copy, and the permission you grant in step 3 would not carry over to the real one.

## 2. Open it the first time

This build isn't **notarized** by Apple yet (Apple's malware check, which needs a paid developer account). So the first time you open it, macOS stops it:

> **"PadRemote" Not Opened**<br>
> Apple could not verify "PadRemote" is free of malware that may harm your Mac or compromise your privacy.

Click **Done** (not *Move to Trash* or *Move to Bin*), then allow it:

**macOS 15 Sequoia and later**

1. **System Settings → Privacy & Security**
2. Scroll down to **Security**: *"PadRemote" was blocked to protect your Mac.*
3. Click **Open Anyway**, confirm with your password or Touch ID, then **Open Anyway** again.

The button only appears for a short while after macOS blocked the app. If it isn't there, try opening PadRemote again, then come back.

**macOS 13 Ventura and 14 Sonoma**

In Applications, **Control-click PadRemote → Open**, then **Open** in the dialog.

macOS remembers this for the copy you allowed, and from then on it opens like any other app. **Deleting PadRemote and dragging it in again, or downloading a new version, gives you a new copy, and macOS asks again.** Same steps, and Accessibility needs granting again too (see [Updating](#updating)).

<details>
<summary>Prefer the terminal?</summary>

The block comes from the "downloaded from the internet" tag macOS puts on the file. Removing the tag does the same as **Open Anyway**:

```sh
xattr -dr com.apple.quarantine /Applications/PadRemote.app
```

To check the download first, compare it with the `PadRemote.dmg.sha256` file on the [release page](https://github.com/padremote/padremote/releases/latest):

```sh
shasum -a 256 ~/Downloads/PadRemote.dmg
```
</details>

## 3. Grant Accessibility

PadRemote lives in the **menu bar** (look for the ●● icon). It has no window and no Dock icon. Find it again any time with **Cmd-Space → PadRemote**.

macOS asks for **Accessibility** the first time. An app that moves your cursor can't work without it:

**System Settings → Privacy & Security → Accessibility** → turn on **PadRemote**

PadRemote notices the grant right away. You don't need to restart it. Until you grant it, the menu says **Needs Accessibility permission**.

## 4. Scan the QR with your phone

PadRemote opens its connect page on launch. You can also open it from the menu bar icon → **Connect a device…**

1. Open the **Camera** app on your phone.
2. Point it at the code. Don't take a photo.
3. Tap the link that appears.

The whole phone screen is now the trackpad. **Don't post that QR anywhere.** Until the phone's first connection, it's the key to your computer.

➡ [Getting started](https://github.com/padremote/padremote/blob/main/docs/user/getting-started.md) covers the rest: more than one device, forgetting a device, and the menu.

---

## Start at login (optional)

A copy you drag into Applications doesn't start by itself after a restart, so your phone has nothing to connect to until you open it. To make it start with your Mac:

**System Settings → General → Login Items & Extensions → Open at Login → +** → choose **PadRemote**

It then opens the connect page each time you log in. Close the tab if you don't need it.

## Updating

1. Quit PadRemote: menu bar icon → **Quit PadRemote**.
2. Download the new **PadRemote.dmg** and drag it into Applications again. Choose **Replace**.
3. Open it, and allow it once more in **Privacy & Security** (step 2).
4. **Grant Accessibility again.** macOS ties the grant to the exact build, so after an update the switch can still look *on* while the cursor doesn't move. In **Privacy & Security → Accessibility**, select PadRemote, remove it with **–**, then open PadRemote and grant it fresh.

Your settings and paired phones are kept, so you don't need to scan again.

## Uninstalling

1. Menu bar icon → **Quit PadRemote**.
2. Drag **PadRemote** from Applications to the Trash.
3. If you added it, remove it from **Login Items**, and from the **Accessibility** list.

Settings and pairings stay in `~/Library/Application Support/PadRemote`, in case you reinstall. Delete that folder if you don't want anything left behind.

---

## Something's not right

| What you see | What to do |
|---|---|
| *"PadRemote" Not Opened*, again, after deleting and reinstalling or updating | Expected: every new copy needs **Open Anyway** once more (step 2). [More →](https://github.com/padremote/padremote/blob/main/docs/user/troubleshooting.md#padremote-not-opened) |
| *"PadRemote" is damaged and can't be opened* | The app no longer matches its signature, usually because a download didn't finish. Download it again and check it with `shasum` (see *Prefer the terminal?* above). |
| Accessibility is on, but the cursor doesn't move | The grant belongs to an older build. Remove PadRemote from the list with **–** and grant it again. |
| PadRemote quits right away | Another copy is already running. Often it's one built with `./install.sh`, in `~/Applications`. Keep one: `./install.sh --uninstall` removes the built copy. |
| The phone says *this site can't be reached* | PadRemote isn't running (Cmd-Space → PadRemote), or the phone is on a different Wi-Fi. |

Anything else: [Troubleshooting](https://github.com/padremote/padremote/blob/main/docs/user/troubleshooting.md), or [open an issue](https://github.com/padremote/padremote/issues).

## Building it yourself instead

If you have Rust and Node, `./install.sh` in a clone of the repo builds the same app, installs it to `~/Applications`, and sets up the login item for you. See the [README](https://github.com/padremote/padremote#install).
