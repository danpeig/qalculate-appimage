# Qalculate! Qt – unofficial AppImage builds

Automatically generated [AppImage](https://appimage.org/) builds of **[Qalculate!](https://qalculate.github.io/)** (Qt interface) for Linux, for both **x86_64 (AMD64)** and **aarch64 (ARM64)**.

An AppImage is a single file that runs on most Linux distributions without installation: download it, make it executable, run it.

> [!IMPORTANT]
> **These builds are unofficial.** They are produced automatically by a GitHub Actions workflow from the upstream source code, and are **not made, reviewed, endorsed or supported by the Qalculate! authors**. See the [disclaimer](#disclaimer).

## Download

Get the latest build from the **[Releases page](../../releases/latest)**. Pick the file that matches your CPU:

| CPU | File |
| --- | --- |
| Intel / AMD 64-bit (`uname -m` → `x86_64`) | `Qalculate-Qt-<version>-x86_64.AppImage` |
| ARM 64-bit, e.g. Raspberry Pi 4/5 with a 64-bit OS (`uname -m` → `aarch64`) | `Qalculate-Qt-<version>-aarch64.AppImage` |

```sh
chmod +x Qalculate-Qt-*.AppImage
./Qalculate-Qt-*.AppImage
```

SHA-256 checksums are published next to each file (`.sha256`). To verify a download:

```sh
sha256sum -c Qalculate-Qt-<version>-<arch>.AppImage.sha256
```

The builds are made on Ubuntu 22.04 (glibc 2.35), so they should run on any distribution that is as new as, or newer than, that.

## Updating

Each AppImage contains update information pointing at this repository, so it can be updated in place with a tool that supports AppImage delta updates, for example:

- [AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate)
- [Gear Lever](https://flathub.org/apps/it.mijorus.gearlever), [appimaged](https://github.com/probonopd/go-appimage) or other AppImage managers

Only the changed parts of the file are downloaded. The AppImage does not update itself; you need one of the tools above (or you can simply download the newest release by hand).

## How it works

A scheduled workflow runs every day and checks the [qalculate-qt](https://github.com/Qalculate/qalculate-qt) repository for a new version tag. When a version appears that has no release here yet, the workflow:

1. builds the newest [libqalculate](https://github.com/Qalculate/libqalculate) and the matching [qalculate-qt](https://github.com/Qalculate/qalculate-qt) from source, on x86_64 and aarch64 runners;
2. bundles them with the required Qt libraries into an AppImage (using [linuxdeploy](https://github.com/linuxdeploy/linuxdeploy) and its Qt plugin);
3. publishes both AppImages, checksums and update files as a new GitHub release, tagged with the upstream version number.

A release can also be rebuilt by hand: open the **Actions** tab, choose **Build Qalculate! Qt AppImage → Run workflow**. By default a manual run rebuilds the latest upstream version and overwrites the files of its release.

The only source changes applied during the build are small patches that make libqalculate's translation path relocatable, which is required for it to work from inside an AppImage. Nothing else in the upstream code is modified.

## Build script

The complete build is defined in a single workflow file:

**[`.github/workflows/autogenerate.yml`](https://github.com/danpeig/qalculate-appimage/blob/main/.github/workflows/autogenerate.yml)**

You are welcome to read it, copy it, or adapt it for your own purposes, for example to package a different version, a different Qalculate! interface or another Qt/GTK application. If you reuse it, a link back to this repository is appreciated but not required.

## Disclaimer

- These AppImages are **unofficial, community-made, automatically generated** builds. They are provided **as is, without warranty of any kind**.
- This repository is **not affiliated with, authorized by or endorsed by** the Qalculate! authors or project.
- Because the builds are automated, they are not individually tested or reviewed by a person before publication. If you need a build you can fully trust, use the official sources listed on the [Qalculate! download page](https://qalculate.github.io/downloads.html) or build from source yourself (the workflow above shows how).
- Problems with the **packaging** (the AppImage does not start, missing files, update issues) can be reported in this repository's [issues](../../issues). Problems with **Qalculate! itself** (calculation errors, interface bugs, feature requests) should go to the upstream project: see the [libqalculate issue tracker](https://github.com/Qalculate/libqalculate/issues). Please do not ask the Qalculate! authors for support on these builds.

## Credits

All credit for Qalculate! belongs to its authors:

- **Hanna Knutsson**: author and maintainer of libqalculate, Qalculate! GTK and Qalculate! Qt (see the `AUTHORS` files in the [upstream repositories](https://github.com/Qalculate)).
- **Niklas Knutsson**: original author of Qalculate!, which dates back to 2003.
- Everyone else who has contributed code, translations, definitions and bug reports to the project.

Official links:

- Website: <https://qalculate.github.io/>
- Manual: <https://qalculate.github.io/manual/index.html>
- Official downloads: <https://qalculate.github.io/downloads.html>
- Source code: <https://github.com/Qalculate> ([libqalculate](https://github.com/Qalculate/libqalculate), [qalculate-qt](https://github.com/Qalculate/qalculate-qt), [qalculate-gtk](https://github.com/Qalculate/qalculate-gtk))

Qalculate! is free software, released under the **GNU General Public License, version 2 or (at your option) any later version**. The corresponding source code for every build published here is the upstream source at the release tag named in each release.

Thanks also to the [AppImage](https://appimage.org/) project and the [linuxdeploy](https://github.com/linuxdeploy/linuxdeploy) and [appimagetool](https://github.com/AppImage/appimagetool) authors, whose tools make these builds possible.

## Donations

**Please do not donate to this repository.** I do not accept donations for these builds; all the credit and the work behind them belong to the author of Qalculate!.

If you find Qalculate! useful, please support its author, **Hanna Knutsson**, who develops and maintains it, using the donation link on the official website:

**[paypal.me/HannaKnutsson](https://www.paypal.me/HannaKnutsson)**

(Donation details are listed on the official site, <https://qalculate.github.io/>, which is the place to check for any changes.)
