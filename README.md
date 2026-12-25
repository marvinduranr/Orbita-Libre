# Órbita Libre

**A flat SVG icon theme for dark KDE Plasma desktops.**
Version 4.6 · MarvinNation · CC BY 4.0

[View on OpenDesktop](https://www.opendesktop.org/p/2384935/) · [View on KDE Store](https://store.kde.org/p/2384935/)

![Órbita Libre preview](previews/Cover.png)

Órbita Libre uses transparent backgrounds and single-color silhouettes. Mint folders leave room for Dolphin thumbnails. File icons share a folded corner, with a different symbol for each family. The four main colors are mint `#72DAD0`, sky blue `#92C7FF`, lavender `#B6A4FF` and peach `#FFAD87`. Explicit folder color variants use additional shades.

## New in 4.6

Órbita Libre 4.6 adds 96 application icon filenames, bringing the theme to 1,614 SVG files. All 1,518 SVGs from version 4.5 are unchanged.

New coverage includes Brave, Google Chrome, Claude, Thunar, Nautilus, DBeaver, Alacritty, Kitty, Vim, Proton Mail and WPS Office. Several filenames point to the same design so different launchers can find it.

## Install on KDE Plasma 6

1. Download [**Orbita-Libre-4.6.tar.gz**](https://github.com/marvinduranr/Orbita-Libre/releases/download/v4.6/Orbita-Libre-4.6.tar.gz).
2. Open System Settings, search for **Icons** and choose **Install from File**.
3. Select the archive, choose **Órbita Libre** and click **Apply**.

For a manual installation, extract the archive into `~/.local/share/icons/`. Check that `~/.local/share/icons/Orbita-Libre/index.theme` exists directly inside the theme folder. The source bundle contains the same installable folder alongside this guide.

Keep Breeze and Breeze Dark installed for fallback icons. This edition targets dark desktops. Some pastel icons may have low contrast on light surfaces.

## Explore the theme

![Application icons contributed by djimn](previews/apps2_orbitalibre.png)

![File and folder families](previews/Files.png)

The 1,614 SVG filenames include aliases and symbolic variants. Several applications and file types share artwork. Coverage includes 383 file type names, 217 place icons, 162 settings names, 136 actions, 227 application names, 73 categories, 50 devices and 366 status names.

![Plasma controls](previews/Desktop.png)

## Dolphin previews

Enable **Show Previews** in Dolphin. Open its settings, find **Previews** and enable **Folders** and the desired media types. A file thumbnail can replace its file-type symbol.

If normal folders are mint but folders with previews are blue, check for two competing directory thumbnailers. On the Bazzite test system, enabling **Folders** and disabling only **ROM Properties Page (directory thumbnailer)** restored mint backgrounds. Keep the separate ROM file thumbnailer enabled. Apply the change and open a fresh Dolphin window. This optional setting can affect specialized ROM directory previews. Re-enable the directory thumbnailer to undo it.

## Compatibility

- The theme targets application launchers, including Steam, Heroic and Lutris. This release includes icons for Kapman and the Wine launcher named `9A22_Northgard.0`. Games using a shared launcher or a generic file icon may inherit its appearance.
- Some apps send their own tray images to Plasma. ChatGPT, ZapZap and OpenRGB did this on the test system. Absolute icon paths in desktop entries can also bypass the theme.
- If a panel icon looks stale, reopen the app or sign out and back in when convenient.
- The public launcher mark is an orbit. A launcher configured with a distribution-specific icon may need to be set to `start-here` manually.
- The package contains no scripts and does not edit launchers, Dolphin settings or thumbnails.

## Update or remove

Switch to Breeze first. If you installed manually, move the previous `Orbita-Libre` directory to a backup location outside the icons directory. Extract the new version and select it. To uninstall, switch themes and remove only the manually installed directory, or use the removal control in System Settings for a managed installation.

## Credits

[djimn](https://github.com/djimn) contributed the new application icons in [pull request #1](https://github.com/marvinduranr/Orbita-Libre/pull/1).

Designed by **MarvinNation** with AI-assisted SVG development. Original work is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE) and [NOTICES.md](NOTICES.md).
