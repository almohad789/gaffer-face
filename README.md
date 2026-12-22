# Gaffer Face

A small free Windows tool for **Football Manager 27** that shows your own photo instead of the 3D avatar on your manager profile.

![Gaffer Face window](screenshot.png)

- No BepInEx, and no manager ID to find
- Doesn't modify any game files: it adds a small skin to your Documents folder
- One click to remove it
- English, French, Spanish, German and Italian

**[Download the latest version](https://github.com/almohad789/gaffer-face/releases/latest)**

## How to use it

1. Start FM27 at least once, so that its folder exists in your Documents.
2. Open `Gaffer.Face.exe`, choose a PNG or JPG photo and click **Install the photo**.
3. In FM27, open **Preferences** and select the **Gaffer Face** skin.

A cut-out photo with a transparent background, cropped at the neck, looks best. The tool resizes it to 250 x 250.

To change the photo, install another one, then reload the skin or restart the game.

To remove it, click **Remove the photo**, then switch back to the default skin in Preferences.

## Good to know

- FM only allows one active skin, so Gaffer Face replaces your current one.
- One photo at a time, in menus only (not in the 3D match).
- Tested on the manager profile. If another screen still shows the avatar, please open an issue.
- The exe isn't signed, so Windows may show a warning the first time.
- The tool doesn't connect to the internet. The Ko-fi link opens your browser only if you click it.
- Your photo stays on your PC, and its metadata (location, device, author) is removed from the installed copy.
- The code was written with AI help.

## What it creates

`Documents\Sports Interactive\Football Manager 27\skins\Gaffer Face`, with three files: `photo.png`, `main.uss` and `skin.json`.

If you choose the FM27 folder yourself, the tool also remembers it in `%APPDATA%\Gaffer Face\folder.txt`.

## Alternative

If you already use BepInEx, have a look at [FM27 Manager Photo by biavva](https://sortitoutsi.net/content/78081/fm-manager-photo-put-your-own-photo-on-your-manager).

---

Unofficial tool, not affiliated with Sports Interactive or SEGA.