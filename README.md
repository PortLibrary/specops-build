# Spec Ops: The Line for iPhone and iPad · Build your own IPA

Build **Spec Ops: The Line** (Xbox 360) as a native iOS app from your own disc. GitHub supplies the Mac, so you can start the build from a phone. No emulator and no JIT.

**[Open the phone build guide](https://ibuhs.github.io/xbox360-ipa/#SpecOpsiOS)** · [Create a private copy](https://github.com/ibuhs/xbox360-ipa/generate) · [Spec Ops: The Line on PortLibrary](https://portlibrary.com/port/spec-ops-the-line-ios/)

The port is the work of [ibuhs](https://github.com/ibuhs/SpecOpsiOS). This repository is the [xbox360-ipa](https://github.com/ibuhs/xbox360-ipa) builder with Spec Ops: The Line already selected. The game files have to come from a disc you own.

## What you need

- A free GitHub account
- Your Xbox 360 disc as a full, unpacked ISO image
- An iPhone or iPad on iOS or iPadOS 26 or later, which the Metal renderer needs
- Your own signing or sideloading tool

| Disc | Media ID | Version | Used for |
| --- | --- | --- | --- |
| World (English, French, Spanish) | `22D4312F` | 0.0.0.6 | `default.xex` for the build, and the ISO to play |

Other revisions are refused, because the file is checked by SHA-256.

## Build

1. **Create a private copy.** Make a new repository from the [builder template](https://github.com/ibuhs/xbox360-ipa/generate) and choose **Private**. The build does not run in a public repository.
2. **Prepare the game.** In your copy, open **Actions → 1. Prepare game → Run workflow** and enter `SpecOpsiOS`. This imports the port and creates a draft release.
3. **Get `default.xex`.** Open the [phone build guide](https://ibuhs.github.io/xbox360-ipa/#SpecOpsiOS), tap **Choose ISO from Files** and pick your disc image. The page reads the image on your device and does not upload it. Keep the file name.
4. **Start the build.** In your copy, open **Releases** and edit the `game-input` draft. Attach `default.xex` in the **Attach binaries** box and wait until the upload has finished. Then choose **Publish release**. The build starts by itself.
5. **Download your IPA.** Open **Actions → 2. Build unsigned IPA**, select the finished run and download **unsigned-ipa** under **Artifacts** within three days. Unzip it once.

Our own build took about three minutes. GitHub can make you wait for a free Mac first; if the run fails with "not acquired by Runner", choose **Re-run jobs**. macOS runners use up the included Actions allowance faster than Linux ones, so check your [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) first.

## Install and play

1. Sign the IPA and install it.
2. Copy your disc image into the app's Documents folder with this exact name: `Spec Ops - The Line.iso`
3. Open **Spec Ops** from the Home Screen. If your build shows a **Preparing shaders** screen, let it finish.

Use a gamepad if you can. The touch controls work too: tap **Layout** to move the buttons.

## Status

These are the results ibuhs reports for the port, which is experimental. A build made on GitHub may behave differently.

| Area | State |
| --- | --- |
| Story | No chapter played from start to finish. On a Mac, every campaign map up to the epilogue was opened and looked at for about 20 seconds per checkpoint |
| iPhone | The prologue and part of the first chapter on an iPhone Duo, 12 minutes without a crash |
| Frame rate | Mean 30.0 FPS in play. The game's cap is 30 |
| Saves | Checkpoint saves are written. Resume Game after a restart worked on a Mac |
| Online | Xbox Live features and downloadable content are not available |

New effects can pause the game for a moment the first time they appear. The [port's own README](port/README.md) covers controls, settings, performance and technical details.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| "Missing default.xex" in the guide | Choose the full ISO, not an extracted folder |
| "Different game revision" | Compare the media ID of your disc with the table above |
| "no assets to download" in the build log | The release was published before the upload had finished. Check that `default.xex` is listed under the release, then choose **Re-run jobs** |
| No build after publishing | Check that your copy is private, then run **2. Build unsigned IPA** on `main` |
| The build stops at the file check | Attach `default.xex` to the `game-input` release with its original name, then run the build again |

## Keep game files private

`default.xex` and the finished IPA contain the game's code. Keep them in your private copy, and never attach them to a public repository, an issue or a chat.

## Credits

- Port and builder: [ibuhs](https://github.com/ibuhs)
- Recompilation: [ReXGlue](https://github.com/rexglue/rexglue-sdk)
- Metal renderer: based on XeniOS and Xenia

The imported files keep their original notices. Spec Ops: The Line and all related names and characters belong to their respective owners. This project is not affiliated with them, Microsoft or Apple.
