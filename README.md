<div align="center">

# Custom Browser

Put your wallpaper behind the sites you use, switch tabs by sight, and capture more than one screen.

**[Download Custom-Browser.zip](https://github.com/whitcore/custom-browser/releases/latest/download/Custom-Browser.zip)** &nbsp; · &nbsp; [Install](#install) &nbsp; · &nbsp; [Release notes](https://github.com/whitcore/custom-browser/releases/latest)

<img src="media/tour.gif" width="900" alt="Before and after applying wallpapers to GitHub, YouTube, ChatGPT, X, Reddit and Google Images">

[Glass Ground](#glass-ground) &nbsp; / &nbsp; [Tab Switcher](#tab-switcher) &nbsp; / &nbsp; [Screenshot](#screenshot) &nbsp; / &nbsp; [New Tab](#new-tab)

</div>

## Install

1. Download **[Custom-Browser.zip](https://github.com/whitcore/custom-browser/releases/latest/download/Custom-Browser.zip)** and extract it to a folder you can keep. The green **Code** menu only downloads this guide and its GIFs.
2. In Chrome 130 or later, open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the folder containing `manifest.json`.
4. Pin **Custom Browser**, refresh your tabs, then open the extension on a website.

**Updating?** Replace the files in the original folder, click **Reload** on the extension card and refresh open tabs. Your saved settings take priority over new defaults.

## Glass Ground

Open **Glass Ground** and turn on the switch beside the domain. Click **Change wallpaper** to choose a JPG, PNG, WebP or animated GIF. The same wallpaper appears on your new tab and the sites you enable.

<img src="media/glass-ground.gif" width="900" alt="Enabling Glass Ground on ChatGPT, choosing a forest photo and adjusting blur, dimming, opacity and saturation">

For busy photos, raise **Dimming** to keep light text readable. Increase **Opacity** for a stronger tint or **Blur** to soften detail. Choose **Light** or **Dark** and keep the site's text color, follow the theme or pick your own.

### Fine-tune a single panel

Click **Pick element**, then click a header, sidebar or player. Adjust its opacity and blur and select **Done**. The rule stays on that site. Select the same element and click **Reset** to remove it.

<img src="media/picker.gif" width="900" alt="Selecting the GitHub header and changing its opacity and blur independently of the page">

## Tab Switcher

Tap <kbd>Alt</kbd> + <kbd>&#96;</kbd> to jump back to your previous tab in either ordering mode. Hold <kbd>Alt</kbd> to browse, move the pointer over a tab and release to switch. **Dock Mode** enlarges nearby icons and lifts the top edge of the strip.

<img src="media/tab-switcher.gif" width="900" alt="Moving across six tabs in Dock Mode, switching from Google Images to ChatGPT and browsing by title">

| While the switcher is open | Action |
| --- | --- |
| <kbd>←</kbd> / <kbd>→</kbd> or <kbd>Tab</kbd> | Move the selection |
| <kbd>Shift</kbd> with the shortcut | Cycle backwards |
| <kbd>Enter</kbd> or click | Open the selected tab |
| Middle-click a tile or press <kbd>Delete</kbd> | Close a tab |
| <kbd>Esc</kbd> | Cancel |

<details>
<summary><strong>Change the shortcut, tab order, titles and size</strong></summary>

Click the pencil in **Tab Switcher** and press your preferred combination. Choose **Recent** for the order you visited tabs or **Window** for their position in Chrome. Switch between icons and titles, pick a tile size, then tune the background opacity and blur.

<img src="media/shortcuts.gif" width="900" alt="Setting Ctrl plus backtick, Recent order, large titled tiles, Dock Mode and background effects on YouTube">

For long tab strips, move toward either edge to scroll. The middle stays still. For local HTML files, enable **Allow access to file URLs** in the extension's Chrome details and reload the file.

</details>

## Screenshot

Press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> or open **Screenshot → Select area**. Drag to draw a box, move it by its center, and resize it from any edge or corner. Use **Copy** or **Save** for a PNG.

<img src="media/screenshot.gif" width="900" alt="Drawing and resizing a selection on a GitHub repository and saving the cropped PNG">

<kbd>Ctrl</kbd> + <kbd>C</kbd> copies on secure pages. <kbd>Enter</kbd> saves the file. <kbd>Esc</kbd> exits. Change the shortcut with the pencil in **Screenshot**.

<details>
<summary><strong>Capture a single element or the visible area</strong></summary>

Hover to outline an element and click once to select it. **Visible area** selects everything currently in view.

<img src="media/element.gif" width="900" alt="Selecting a YouTube thumbnail to copy, then choosing the visible area">

</details>

### Beyond the bottom of the screen

Keep dragging at the edge to scroll, or choose **Full page**. Stay on the tab while Custom Browser captures each section and returns to your starting position.

<img src="media/scroll.gif" width="900" alt="Extending a selection down GitHub and inspecting the entire page saved as one tall PNG">

Infinite feeds are limited to the content loaded when you start. Very large captures are scaled down to fit 64 megapixels and 32,760 pixels per side.

## New Tab

Open a new tab to see your wallpaper and a glass search field. Search Google or type a web address to go straight there.

<img src="media/new-tab.gif" width="900" alt="Opening a GitHub repository from the glass search field over a lake wallpaper">

<details>
<summary><strong>Permissions, privacy and limitations</strong></summary>

- Site access lets the extension apply styles, listen for shortcuts in pages and embedded players, and capture the active tab. **Ask on new sites** controls the wallpaper prompt.
- Tab and favicon access powers the switcher. Clipboard write access lets **Copy** place a PNG on the clipboard.
- Chrome stores preferences and wallpaper files locally. The extension processes screenshots on your device. When Google displays a profile photo, the extension can keep its image URL for the browser session. If the photo is unavailable, the profile button stays hidden.
- Chrome internal pages and other protected pages restrict extensions. Browser and system shortcuts can take precedence. Site updates can change which panels are selectable.
- The GIFs use public pages in a separate browser profile. The cursor, shortcut hints, browser frame and file chooser are illustrations. Website content and marks belong to their respective owners.

</details>
