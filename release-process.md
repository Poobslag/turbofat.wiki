
It would be nice to automate some of this. But, we don't want to waste time automating a process while it's still in flux.

# Weekly Releases
## Version number

Before releasing, make sure the version number is up to date. Versions follow the convention `0.MMdd` where `MM` is the 2-digit month and `dd` is the 2-digit day. Add +0.2 for each year past 2020. For alpha/beta releases, add +0.2/0.4 to the release number respectively. 

Update the version number in the following locations:
  * Project settings -> Application -> Config -> Version
  * Export Presets -> Windows Desktop (Runnable) -> Options -> File Version
  * Export Presets -> Windows Desktop (Runnable) -> Options -> Product Version
  * Export Presets -> Mac OSX (Runnable) -> Options -> Short Version
  * Export Presets -> Mac OSX (Runnable) -> Options -> Version
  * Export Presets -> Android (Runnable) -> Version -> Name

## Building the artifacts

In the Export Presets Dialog select Export All -> Release

Zip the **Windows release** (the .exe and .pck file; do not include the .gitkeep) into a file called `turbofat-win-v0.????.zip`, using the appropriate version number.

Zip the **Linux release** (the .x86_64 and .pck file; do not include the .gitkeep) into a file called `turbofat-linux-v0.????.zip`, using the appropriate version number.

Rename the **Mac OSX release** zip file to `turbofat-ios-v0.????.zip`, using the appropriate version number.

Rename the **Android release** apk file to `turbofat-android-v0.????.apk`, using the appropriate version number.

## Upload the files to GitHub

Set the fields appropriately:

| Field | Value |
| - | - |
| Tag Version | v?.???? |
| Target | master |
| Release title | ?.???? |
| Description | A few paragraphs about what changed in this release |

Upload the Windows, Linux, Mac/OSX and Android releases to GitHub.

# Milestone Releases

Milestone releases are less frequent and involve some extra steps.

  * Before the release, ensure save data is backwards-compatible.
  * Before the release, try out the game on different target platforms.
  * Perform the release.
  * Back up the code and resources to google drive.
  * Back up the code and resources to a thumb drive.
  * Back up the lore and design docs.
  * Spend the following week [refactoring](https://github.com/Poobslag/turbofat/wiki/Refactoring-Week).