<div align="center">

# WebM Browser

### Your browser for browsing, productivity, privacy, and media.

A modern Chromium-based browser for Windows, bringing everyday browsing tools and useful extras together in one compact experience.

[**Download the latest release**](https://github.com/Xplore-code/WebM-Releases/releases/latest) · [Report an issue](https://github.com/Xplore-code/WebM/issues)

</div>

---

## A look inside WebM

<p align="center">
  <img src="assets/homescreen.png" alt="WebM home screen with clock, calendar and currency widgets, shortcuts and a search bar over a custom wallpaper" width="100%">
</p>

WebM pairs a compact browser layout with a home screen and interface you can shape. Pick a theme, set your own wallpaper, choose your widget styles and make the browser feel like yours.

## What's new in 1.1.0

### Bookmarks, reading and sharing

- **Import bookmarks from Chrome or Edge.** Open **Library → Bookmarks → Import** and choose Chrome, Edge or an exported HTML file. Every profile is read, folders are flattened and duplicates are skipped, so switching to WebM takes a minute.
- **Reader mode** for long articles. Press **F9**, or use the right-click or main menu. Change the text size and switch between Light, Sepia and Dark. Press **F9** or **Esc** to close. It runs on your PC and nothing is sent anywhere.
- **QR code for this page.** Right-click or use the main menu to open the page you are on from your phone. The code is made on your PC.
- **Define a word.** Select a word, right-click and choose **Define** (English, then Tagalog). The word is only sent when you choose Define. **Search the web for ...** is there too.

### Home screen

- **Rebuilt Customize panel** with section cards, segmented switches and searchable drop-downs, plus an **All settings** button at the bottom.
- **Layout lock.** A padlock button next to the settings button stops widgets, the search bar and shortcuts from being moved by accident.
- **Widget styles.** 14 clock styles (8 digital, 6 analog), four calendar views and four currency views.
- **Search bar and shortcuts.** Set the bar's width and height, shortcut size, shortcuts per row and a new vertical list style. Drag one tile onto another to reorder.
- **Animated logo** and a new tagline: *Fast. Private. Yours.*
- **All animation only appear if animation effect is toggled on at windows visual settings

### Privacy and security

- **Privacy levels.** Choose **Standard** or **Strict** in one click. Strict adds HTTPS-only mode and fingerprint protection.
- **Tidier Privacy settings.** Collapsible sections show how many switches are on.
- **Stronger ad blocking** now includes HaGeZi Light and is on by default for new profiles. Dedicated TikTok, Yandex and Yahoo ad hosts are blocked even when a list allows them.
- **Your own filter rules.** Add rules in **Settings → Privacy → Ad and tracker blocking**. List updates never remove them.
- **No more freezes** while filter lists update. The engine is now built in the background.
- **Safer by default.** Third-party cookie blocking now tells sites like `bank.com.ph` and `other.com.ph` apart, sign-in popups need the exact host, extensions can no longer read local files, and the cookie file is encrypted.
- **Full-screen notice.** WebM tells you when a page takes the whole screen, and **Esc** always exits.

### Downloads and media

- **Picture-in-Picture** now pops out only the video. The site stays open in its tab.
- **Closing during a download** asks whether to cancel, stop, or **keep downloading** from the system tray. WebM quits by itself when the last download finishes.
- **`.torrent` files** from websites go straight to Torrents.
- Fixed a direct download that could stay at 0 % when **Ask before downloading files** was on.

<details>
  <summary><strong>Included from 1.0.56</strong></summary>
  <br>

  - Smooth animations across the app. Turn them off in **Settings → Appearance → Effects → Animation effects**.
  - An update bubble under the settings icon with **Install update** or **Not now**, and a **Check for updates** button in **Settings → About**.
  - Risky downloads (programs, scripts, macro files, disguised names) ask where to save first. Turn this off in **Settings → Privacy → Protection**.
  - **Ctrl+T** opens a search box for a new tab. Type a site name like `youtube` to open its home page, or search the web.
  - **Ctrl+K**, **Ctrl+B**, **Ctrl+E** and **Ctrl+/** are free for websites to use.
  - An option to hide the PiP button on videos (**Settings → Layout & tabs → Floating windows**).
  - Updated to Electron 45.5.0 (castLabs).
</details>

See the [1.1.0 release notes](https://github.com/Xplore-code/WebM-Releases/releases/tag/v1.1.0) for the full list.

---

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎨 Custom appearance</h3>
      Choose from Glass, Smooth Glass, Classic Modern, Adaptive Wallpaper, and Site Colors themes. Personalize the browser with your own wallpaper and accent colors.
    </td>
    <td width="50%" valign="top">
      <h3>🛡️ Privacy and security</h3>
      Rust-powered ad and tracker blocking, custom filter rules, Standard and Strict privacy levels, Secure DNS options, cookie controls, and site-specific permissions in one place.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🏠 Customizable home screen</h3>
      Clocks, calendars, currency converter, shortcuts and a search bar, all movable, resizable and lockable in place.
    </td>
    <td width="50%" valign="top">
      <h3>📖 Reader mode</h3>
      Strip a long article down to clean text with your choice of size and colors. Press <strong>F9</strong>.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔖 Bookmark import</h3>
      Bring your bookmarks over from Chrome, Edge or an HTML file in a few clicks.
    </td>
    <td width="50%" valign="top">
      <h3>📱 QR code for any page</h3>
      Send the page you are reading to your phone. The code is made on your PC.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 RAM management</h3>
      Choose a memory mode, let idle tabs sleep, and restore your last session without loading every tab at once.
    </td>
    <td width="50%" valign="top">
      <h3>🪟 Split-view browsing</h3>
      Work with multiple web pages side by side in one browser window.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🪟 Floating browser window</h3>
      Open an entire website in a separate movable floating window while continuing to use your main browser.
    </td>
    <td width="50%" valign="top">
      <h3>🎬 Picture-in-Picture</h3>
      Keep supported videos playing in a small floating player while you browse other pages. Only the video moves.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⬇️ Downloads and torrents</h3>
      Manage direct downloads and torrents in one built-in screen, with keep-downloading-after-close support.
    </td>
    <td width="50%" valign="top">
      <h3>🎵 Music and video player</h3>
      Play supported music, audio and video files with WebM's built-in media player.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🗂️ Tab groups and profiles</h3>
      Group tabs by color and keep work, personal and private browsing apart with separate profiles.
    </td>
    <td width="50%" valign="top">
      <h3>🧩 Browser extensions</h3>
      Extension management is part of the WebM experience. Some extension functionality may still be under testing.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📡 Router and local devices</h3>
      Open router dashboards and other devices on your network, including pages that use plain HTTP or a self-signed certificate.
    </td>
    <td width="50%" valign="top">
      <h3>🔄 Automatic updates</h3>
      The installed version checks for updates in the background and offers <strong>Restart &amp; Update</strong> when one is ready.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🌐 Chromium-based browsing</h3>
      Enjoy everyday web browsing with WebM's Chromium-based engine, including DRM video.
    </td>
    <td width="50%" valign="top">
      <h3>📥 Portable support</h3>
      Choose the portable version to run WebM without a traditional installation.
    </td>
  </tr>
</table>

## Screenshots

<details open>
  <summary><strong>Appearance</strong></summary>
  <br>
  <img src="assets/appearance.png" alt="WebM Appearance settings with glass themes, wallpapers and accent colors" width="100%">
</details>

<details>
  <summary><strong>Privacy and security</strong></summary>
  <br>
  <img src="assets/privacy.png" alt="WebM Privacy and Security settings with Standard and Strict levels and Secure DNS" width="100%">
</details>

<details>
  <summary><strong>Ad and tracker blocking</strong></summary>
  <br>
  <img src="assets/ad_and_tracker_blocking.png" alt="WebM ad and tracker blocking settings with filter lists and Stronger ad blocking" width="100%">
</details>

<details>
  <summary><strong>RAM management</strong></summary>
  <br>
  <img src="assets/ram-management.jpg" alt="WebM RAM Management settings" width="100%">
</details>

<details>
  <summary><strong>Split-view browsing</strong></summary>
  <br>
  <img src="assets/split-view.jpg" alt="WebM split-view browsing with multiple pages" width="100%">
</details>

<details>
  <summary><strong>Downloads and torrents</strong></summary>
  <br>
  <img src="assets/downloads.jpg" alt="WebM integrated downloads and torrent interface" width="100%">
</details>

<details>
  <summary><strong>About WebM</strong></summary>
  <br>
  <img src="assets/about.png" alt="WebM About page showing version 1.1.0" width="100%">
</details>

## Download WebM

Get the latest available release from the **WebM Releases** page:

<div align="center">

[![Latest Release](https://img.shields.io/badge/Download-Latest%20Release-35c98b?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Xplore-code/WebM-Releases/releases/latest)

</div>

Choose the Windows package that suits you:

| Package | Description |
|---|---|
| **Windows Installer** (`WebM-<version>-x64-Setup.exe`) | Install WebM for regular use. Updates itself automatically. |
| **Windows Portable** (`WebM-<version>-x64-Portable.exe`) | Run WebM without installing. Does not update itself: download the new file for each release. |

Open the latest release and download the corresponding `.exe` asset.

## Installation

1. Open the [latest WebM release](https://github.com/Xplore-code/WebM-Releases/releases/latest).
2. Download either the Windows Installer or Windows Portable package.
3. If you downloaded the installer, open it and follow the setup instructions.
4. If you downloaded the portable package, run the executable from your chosen folder.

## Release history

| Version | Highlights |
|---|---|
| **1.1.0** | Bookmark import from Chrome and Edge, reader mode, QR code for a page, Define, rebuilt home screen Customize panel with widget styles and layout lock, Standard and Strict privacy levels, custom filter rules, stronger security defaults, real Picture-in-Picture, keep downloading after close. |
| 1.0.56 | Smooth animations, update bubble, save-location prompt for risky downloads, Ctrl+T search box, Electron 45.5.0. |
| 1.0.52 | Faster session restore (only the last tab loads), router and local-network support, Rust ad blocker, optional Stronger ad blocking. |
| 1.0.51 | Previous release. |

Every release lists its changes on the [Releases page](https://github.com/Xplore-code/WebM-Releases/releases).

## Good to know

- **Windows warning on first run:** WebM is an independent project and the installer may not be code-signed, so Windows SmartScreen can show a warning. Choose **More info → Run anyway** if you downloaded it from this page.
- **Updating from an earlier version:** your logins, bookmarks and settings are kept. The cookie file is now encrypted, so do not go back to a version older than 1.1.0 after updating.
- **Router certificate warnings:** when a router uses a self-signed certificate, WebM blocks the page by default and lets you continue for that private address only. Don't use this on public Wi-Fi.
- **Stronger ad blocking** can occasionally break a site. If that happens, turn it off in Settings → Privacy, or use **Allow ads & trackers on this site**.
- **Strict privacy level** may need an exception on a few sites.
- **Your data stays on your device.** WebM has no accounts, no ads and no analytics, and camera, microphone, location and notification requests are denied until you allow them.

## Project information

- **Platform:** Windows
- **Browser engine:** Chromium (Electron 45.5.0, castLabs)
- **Project:** WebM Browser
- **Developer:** KRAM

WebM is an independently developed browser project. Features and compatibility may evolve between releases.

### Third-party components

- [Mozilla Readability](https://github.com/mozilla/readability), Apache-2.0
- [QR Code Generator for JavaScript](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase, MIT
- Definitions from [FreeDictionaryAPI.com](https://freedictionaryapi.com), only when you choose Define

## Support and feedback

Found a bug or have an idea to improve WebM? Open an issue in the [WebM source repository](https://github.com/Xplore-code/WebM).

---

<div align="center">

**WebM Browser**  
Made for everyday browsing.

</div>
