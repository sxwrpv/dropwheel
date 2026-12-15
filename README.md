# Dropwheel

A menu-bar app for macOS. Drag a file, tap a modifier key, and drop the file on a slice of the wheel that opens: convert it to another format, run a tool on it such as Compress, Trim or Edit Metadata, or move and share it.

![The three wheels: convert formats, file tools and file actions](docs/wheels.png)

## How it looks

The wheel changes with the file you drag: an image gets image formats and photo tools, a video gets video ones.

![The wheels for an image, a video and file actions, one after another](docs/wheels.gif)

Tools that need choices open an editor. These are the app's own windows, saved by a debug build.

| Edit Photo | Crop |
| --- | --- |
| ![Edit Photo: light, colour and detail sliders beside the picture](docs/edit-photo.png) | ![Crop editor](docs/crop.png) |

| Trim | Edit Metadata |
| --- | --- |
| ![Trim: the clip, its waveform and start and end times](docs/trim.png) | ![Edit Metadata](docs/metadata.png) |

## Install

On a Mac with macOS 13 or later, Apple silicon or Intel, paste into Terminal:

```bash
curl -fsSL https://github.com/sxwrpv/dropwheel/releases/latest/download/install.sh | bash
```

The same command updates Dropwheel. The installer:

- checks that the download is complete and that the app's signature is intact
- puts Dropwheel where it already is, otherwise in `/Applications`, or in `~/Applications` without admin rights
- installs ffmpeg, webp and pandoc with Homebrew if they're missing (without Homebrew it says how to get them)
- opens Dropwheel, which lives in the menu bar

If the install fails, the copy you had is left in place.

Options go after `bash -s --`:

```bash
curl -fsSL https://github.com/sxwrpv/dropwheel/releases/latest/download/install.sh | bash -s -- --with-libreoffice
```

| Option | Effect |
| --- | --- |
| `--with-libreoffice` | Also installs LibreOffice, used for slides, spreadsheets and some documents |
| `--skip-tools` | Leaves ffmpeg, webp and pandoc alone |
| `--no-launch` | Doesn't open Dropwheel afterwards |

## Uninstall

Quit Dropwheel from its menu bar icon, then:

```bash
rm -rf /Applications/Dropwheel.app ~/Applications/Dropwheel.app
defaults delete dev.dropwheel.Dropwheel
```

The installer may also have added ffmpeg, webp and pandoc with Homebrew. Other apps can use them too, so remove only the ones nothing else needs, for example:

```bash
brew uninstall pandoc
```

## Develop

Needs Swift 6 from Xcode or the Command Line Tools.

```bash
scripts/test.sh            # unit and integration tests
scripts/bundle.sh debug    # build/Dropwheel.app, with the DROPWHEEL_PREVIEW_* hooks
scripts/package.sh         # universal release in dist/: Dropwheel.zip, its SHA-256, install.sh
```

To publish a release, bump `CFBundleShortVersionString` in `Resources/Info.plist`, run `scripts/package.sh`, then:

```bash
gh release create v0.5.0 dist/Dropwheel.zip dist/Dropwheel.zip.sha256 dist/install.sh --title "Dropwheel 0.5.0"
```

The app is ad-hoc signed, so macOS treats each update as a new app: if you let Dropwheel control Pages, it asks again after an update.
