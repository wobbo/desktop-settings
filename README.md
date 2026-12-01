# Desktop Settings for GNOME

*An independent desktop customisation project for GNOME.*

Desktop Settings brings together a number of settings that are normally spread across GNOME Settings, GNOME Shell extensions and other applications.

I've been using GNOME for years, mostly on Debian and Raspberry Pi OS. Although I really like GNOME, there are a few things I've always missed, especially some of the design and convenience of Ubuntu. I started developing Desktop Settings for my own use and gradually turned it into an application that I could share with others.

With my background in design and technology, I wanted to make desktop customisation more visual and easier to understand, without having to read a lot of text or use the terminal for everyday settings.

<img width="370" alt="Desktop Settings – Appearance" src="https://github.com/user-attachments/assets/c8191baa-f9a8-4926-920d-3ff1e3d812df" />

The application is built with **GTK4 and Libadwaita** and follows the familiar design of GNOME Settings. The visual examples adapt to the light and dark styles and accent colours.

The idea is not to replace GNOME Settings or change GNOME itself, but to complement it.

## Download and installation

Desktop Settings is available for:

- **Debian 13 Trixie with GNOME 48**
- **Raspberry Pi OS with GNOME 48**
- **ARM64 and AMD64**

The application, supporting scripts and GNOME Shell extensions are distributed together in a single Debian package.

**[Download Desktop Settings v1.0 (.deb)](https://github.com/wobbo/desktop-settings/releases/download/v1.0/desktop-settings_1.0_all.deb)**

Simply download the package and open it with GNOME Software (with local Debian package support) to install it. For those who prefer the terminal, the package can also be installed with APT from the download directory:

```bash
sudo apt install ./desktop-settings_1.0_all.deb
```

[Releases](https://github.com/wobbo/desktop-settings/releases) · [Source code (v1.0)](https://github.com/wobbo/desktop-settings/releases/download/v1.0/desktop-settings-1.0-source.tar.gz)

## Features

### Appearance

Create and edit your own desktop backgrounds, use different images or solid colours for the light and dark styles, and choose how the backgrounds fit your screen.

### Desktop

Adjust the size, position, arrangement and visibility of desktop icons. You can also add application shortcuts directly to the desktop.

<img width="370" alt="Desktop icon settings" src="https://github.com/user-attachments/assets/d8e86438-9291-489a-bf55-e3364f61cc79" />

### Application dock

Change the position, size, alignment, visibility and behaviour of the dock. I've adapted Dash to Dock and selected the options I find most useful for everyday use.

<img width="370" alt="Application dock settings" src="https://github.com/user-attachments/assets/7584f2e1-0e8d-4ec9-b29a-a88a6bbcd4ac" />

### Top bar

Show application indicators and hardware temperatures in the GNOME top bar. I originally wanted this for monitoring the temperature of my Raspberry Pi, but it is also useful on a regular desktop computer.

<img width="370" alt="Top bar settings" src="https://github.com/user-attachments/assets/300ffcb7-8b9b-4916-8752-18da2d85d5c3" />

### Windows

Configure active screen edges and use quarter tiling to arrange windows in all four corners of the screen.

<img width="370" alt="Window settings" src="https://github.com/user-attachments/assets/60182bd6-38c7-4e01-874e-a7548323e1cb" />

### Show Apps

Organise applications alphabetically or by category, create your own application folders and hide applications you don't want to see.

For this part of the application, I've also developed my own GNOME Shell extension, **Wobbo App Hider**. It allows applications to be hidden from Show Apps and GNOME's application search without uninstalling them. Hidden applications can be made visible again.

There is also a settings button directly in Show Apps, and support for GNOME Fuzzy App Search makes it easier to find applications even when their names are not typed correctly.

### System

Manage applications and commands that run automatically when you log in. You can also create, edit and remove custom application shortcuts, including shortcuts created by Chrome and Chromium.

## Screenshots

<img height="260" alt="Desktop Settings screenshot" src="https://github.com/user-attachments/assets/e357f106-2820-4e2d-b7d2-ad31ff834ef5" />
<img height="260" alt="Desktop Settings screenshot" src="https://github.com/user-attachments/assets/93b6a635-1c5a-40d6-88e0-4ba3f52f52f2" />

## GNOME Shell extensions

Desktop Settings combines its own functionality with existing GNOME Shell extensions. I've modified two extensions in particular to integrate them with the application, simplify their settings and add translations where needed:

- [Desktop Icons NG (DING)](https://gitlab.com/rastersoft/desktop-icons-ng) by **rastersoft**
- [Dash to Dock](https://github.com/micheleg/dash-to-dock) by **michele_g**

The project also makes use of the following extensions:

- [Add to Desktop](https://github.com/Tommimon/add-to-desktop)
- [AppIndicator and KStatusNotifierItem Support](https://github.com/ubuntu/gnome-shell-extension-appindicator)
- [Freon](https://github.com/UshakovVasilii/gnome-shell-extension-freon)
- [Tiling Assistant](https://extensions.gnome.org/extension/3733/tiling-assistant/)
- [GNOME Fuzzy App Search](https://extensions.gnome.org/extension/3956/gnome-fuzzy-app-search/)
- [User Themes](https://extensions.gnome.org/extension/19/user-themes/)

I also developed Wobbo App Hider specifically to work with Desktop Settings.

I would particularly like to thank rastersoft and michele_g. I've been using their extensions for years, and their work has been an important part of this project. Thanks to all the other GNOME extension developers as well.

Earlier project references include [App Hider](https://github.com/LynithDev/gnome-app-hider) and [TopIconsFix](https://extensions.gnome.org/extension/1674/topiconsfix/). Not every referenced extension is necessarily included in the current package.

## Languages

Desktop Settings supports 21 languages. I use GNOME in English myself, but being Dutch, I also wanted the application to be available in Dutch.

The other translations were created with the help of AI. As I only speak Dutch and English, corrections and suggestions from native speakers are very welcome.

## Command-line interface

Desktop Settings also includes a command-line interface intended for opening individual settings pages and applying default profiles, including system-wide defaults.

<details>
<summary>Command-line options and development status</summary>

| Command | Purpose |
| --- | --- |
| `desktop-settings` | Open Desktop Settings. |
| `desktop-settings --help` | Show available command-line options. |
| `desktop-settings --page=desktop` | Open the Desktop page. |
| `desktop-settings --page=dock` | Open the Application dock page. |
| `desktop-settings --page=background` | Open the background settings. |
| `desktop-settings defaults apply --profile=gnome --yes` | Apply the GNOME defaults profile. |
| `desktop-settings defaults apply --profile=ubuntu --yes` | Apply the Ubuntu defaults profile. |
| `sudo desktop-settings defaults install-system --profile=gnome` | Install the GNOME defaults at system level. |
| `sudo desktop-settings defaults install-system --profile=ubuntu` | Install the Ubuntu defaults at system level. |

These commands were documented during development and have not all been verified against the current release. An earlier installed build returned a permission error when launching `/usr/lib/desktop-settings/desktop-settings-cli` through `desktop-settings --help`. The current status still needs to be checked.

The defaults commands modify user or system settings. They are listed for reference, not as a sequence to run.

</details>

## About the project

Desktop Settings started as a personal project alongside my work on GNOME for the Raspberry Pi. I enjoy working on both the design and the technical side of Linux, especially when it makes something easier to use.

For the Raspberry Pi, I also maintain a separate guide: [GUIDE: Install GNOME Ubuntu-like on Raspberry Pi OS Lite](https://forums.raspberrypi.com/viewtopic.php?t=373028#p2233233).

Desktop Settings is an independent project and is not an official GNOME application. I continue to develop it as I use it myself. Feedback, suggestions and translation corrections are welcome through [GitHub Issues](https://github.com/wobbo/desktop-settings/issues).

**[Ernst Lanser (wobbo)](https://github.com/wobbo)**
