# Custom Browser

A Chrome extension for personalizing websites and switching tabs. Requires Chrome 130 or newer.

**[Download Custom-Browser.zip](https://github.com/whitcore/custom-browser/releases/latest/download/Custom-Browser.zip)**

## What’s new in 1.6.2

- **Glass Ground** starts in Dark mode with Theme text color, 0 px blur, 0% opacity, 0% dimming and 100% saturation. **Ask on new sites** is on by default. You choose whether to apply a wallpaper on each site.
- **Tab Switcher** starts with <kbd>Alt</kbd> + <kbd>&#96;</kbd> (the backtick key), Dark theme, Window order and medium icons without titles. The background uses 20% opacity and 5 px blur. Dock Mode is optional and starts off.
- **Dock Mode** now magnifies nearby icons even with reduced motion enabled. In that case the size changes instantly. The switcher uses the same font as the popup, even on sites that override fonts.

Saved preferences take priority over these defaults.

## Install

1. Download the extension ZIP above and extract it to a permanent folder.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the extracted folder containing `manifest.json`.
4. Pin Custom Browser to the toolbar and refresh open websites.

## Glass Ground

Enable the switch next to the website address, choose a wallpaper and adjust the page theme, dimming and blur. Select **Pick element** and click a panel to adjust its background opacity and blur. **Reset** clears that panel’s settings.

## Tab Switcher

Press <kbd>Alt</kbd> + <kbd>&#96;</kbd> to return to the previous tab, or hold Alt and move the pointer to choose a tab. Change the shortcut in the popup. Turn on **Dock Mode** to magnify icons near the pointer. The center of the strip stays still. Move toward either edge to scroll.

## Updates

Replace the files in the original extension folder, click **Reload** in `chrome://extensions` and refresh open pages. Use the extension ZIP linked above. GitHub’s automatic source archives only contain this guide.

## Access

The extension uses website access for keyboard shortcuts and page styling, and tab access to display and switch tabs. Wallpapers and preferences are stored locally in Chrome. Chrome internal pages and other protected pages cannot be customized.
