# Hale

*[Türkçe](tr/README.md)*

Hale is a Linux for desktop and laptop computers. You write what you want in your own words, the
assistant Memo does it, and before anything touches the system you are asked on a screen that no
program can operate for you.

A *hale* is the ring of light around the moon. That ring is the logo and the state of the assistant:
closed when all is well, open when something waits for you.

![Tan, Hale's own desktop: your works on the left, the day as a ring in the sky](pictures/tan.webp)

You choose how it looks while installing, and change it later with one click:

| | |
|---|---|
| ![Ada: a bar at the top, a dock at the bottom](pictures/ada.webp) **Ada**, if you come from a Mac | ![Pano: a start button and a taskbar, icons on the desktop](pictures/pano.webp) **Pano**, if you come from Windows |

## What makes it different

* **A desktop you already know.** Tan, Ada and Pano, each by day and by night, and as many designs of your own as you like.
  See [Making Hale your own](docs/design.md).
* **One field for everything.** Press Meta and type: an app, a file, a setting, or a sentence for Memo.
* **An assistant that asks first.** Memo installs apps and changes sound or display by itself. For
  services, the firewall or an update you hold Enter for two seconds; for what cannot be undone you type your
  password. See [Memo and other agents](docs/memo.md).
* **A system that updates as a whole.** A new version is prepared in the background and starts with the next
  restart. The one before stays on the computer, one step away.
* **No terminal needed.** There is a good one (Alacritty with fish), but nothing in daily use requires it.

| | |
|---|---|
| ![The command field by night](pictures/desktop-night-field.webp) The command field, by night | ![The bronze approval screen](pictures/approval.webp) The approval screen |
| ![Summary page of the installer](pictures/installer-summary.webp) The last page before installing | ![Hale Center says that everything is fine](pictures/hale-merkezi.webp) Hale Center |

The system speaks Turkish and English.

## Version

**1.0 beta.** Updates are signed and arrive by themselves: [Updates and signing](docs/updates.md). What is new in each version is
under [Releases](https://github.com/HaleLinux/image/releases). Back up your files before you install it.

## What it needs

| | at least | recommended |
|---|---|---|
| Memory | 4 GB | 8 GB |
| Disk | 30 GB | more, for your apps and files |
| Processor | 64-bit, Intel or AMD (x86-64) | |

It starts with UEFI, with Secure Boot, and on older computers with BIOS. A model that runs on the computer
itself needs 8 GB of memory or more; without one, Memo uses a model on the internet.

## Documents

| | |
|---|---|
| [Installing](docs/install.md) | the media, the pages of the installer, next to Windows, encryption |
| [Using Hale](docs/use.md) | command field, side panel, activity, approval screen, Hale Center, going back |
| [Making Hale your own](docs/design.md) | the three desktops, by saying it, from a picture, saving your own, back to the default |
| [Small apps](docs/apps.md) | Send, Free Up Space, Backup, First Steps |
| [Memo and other agents](docs/memo.md) | what they may do, who decides, where your words go |
| [Updates and signing](docs/updates.md) | how a new version arrives and how it is signed |
| [Questions and troubles](docs/faq.md) | short answers |
| [Architecture](docs/architecture.md) | the parts and how they talk to each other |
| [Building](docs/building.md) | from the sources to an image and a medium |
| [Testing](docs/testing.md) | what is tested and how |
| [Security](SECURITY.md) | the model, its limits, reporting a problem |
| [Contributing](CONTRIBUTING.md) | how work is done here |

## Repositories

This one holds documents only. The code is kept by subject; every repository builds and tests on its own.

| Repository | What it is |
|---|---|
| [image](https://github.com/HaleLinux/image) | the recipe of the system: Fedora's bootable base and a hand-picked Plasma |
| [core](https://github.com/HaleLinux/core) | the services: `haled`, `hale-session`, the first start, the `hale` command; the contracts between all parts |
| [desktop](https://github.com/HaleLinux/desktop) | the desktops: sky, strip, dock, command field, activity, calendar; window frame and settings |
| [theme](https://github.com/HaleLinux/theme) | colours, window frames, lock and logout screens, KDE's settings |
| [brand](https://github.com/HaleLinux/brand) | the visual rules, logo, icons, wallpapers, font, sounds |
| [ui](https://github.com/HaleLinux/ui) | the toolkit of Hale's own screens; approval screen, login screen, password window |
| [design](https://github.com/HaleLinux/design) | the design of a person: applies it, keeps it through updates, takes it back |
| [apps](https://github.com/HaleLinux/apps) | Send, Free Up Space, Backup, First Steps |
| [center](https://github.com/HaleLinux/center) | Hale Center: state, updates, Memo's rights, history, report |
| [boot](https://github.com/HaleLinux/boot) | boot screen, disk password, boot menu |
| [terminal](https://github.com/HaleLinux/terminal) | Alacritty and fish, set up for Hale |
| [memo-package](https://github.com/HaleLinux/memo-package) | puts Memo into the image |
| [guard](https://github.com/HaleLinux/guard) | watches the assistant from inside the kernel |
| [installer](https://github.com/HaleLinux/installer) | the installer: engine and screens |
| [iso](https://github.com/HaleLinux/iso) | the installation medium |
| [tooling](https://github.com/HaleLinux/tooling) | build machine, test machines |
| [agents](https://github.com/HaleLinux/agents) | how AI agents work on Hale: rules, state of things, releases |

All of them are open to everybody.

## Licence

Code GPL-3.0-or-later, documents and artwork CC BY-SA 4.0. Memo is a project of its own under AGPL-3.0-or-later. Details and full texts: [LICENSE.md](LICENSE.md).
