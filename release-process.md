It would be nice to automate more of this. But, we don't want to waste time automating a process while it's still in flux.

# Weekly Releases
## Before releasing

Run the `Tests.tscn` scene to verify all of the tests pass. Most importantly, the backwards compatibility tests for save data, but the other tests are important too.

Apply any community monster updates.

Update the [PO templates and message files](https://github.com/Poobslag/turbofat/wiki/localization#updating-the-po-template):
  * Run `ReleaseToolkit.tscn` and click `Extract Localizables`
  * Run `pybabel-extract.sh`
  * Run `msgmerge --update --backup=none -N project/assets/main/locale/es.po project/assets/main/locale/messages.pot`

Quit the Godot editor, and run the `generate-export-presets.sh` shell script to update the version number.

## Building the artifacts

In the Export Presets Dialog select Export All -> Release

Run the `package.sh` script to assemble the export results into artifacts suitable for uploading to GitHub and itch.io.

## Upload the files to GitHub

Navigate to the [Turbo Fat releases page](https://github.com/Poobslag/turbofat/releases) and **Draft a new release**.

Set the fields appropriately:

| Field | Value |
| - | - |
| Tag Version | v?.???? |
| Target | main |
| Release title | ?.???? |
| Description | A few paragraphs about what changed in this release |

Upload the Windows, Linux, Mac/OSX and Android releases to GitHub.

Announce the release on Discord.

# Monthly Releases

Monthly releases are less frequent and involve some extra steps.

  * Create a development diary for YouTube.
    * When uploading the video, make sure to set its keywords: `Godot, Turbo Fat, Gamedev`
    * Make sure to link to the itch.io, Github and Discord in the video description.

    ```
    Turbo Fat is an open-source game made with Godot. It is available for free on itch.io and GitHub.
    
    itch.io: https://poobslag.itch.io/turbo-fat
    GitHub: https://github.com/Poobslag/turbofat
    Twitter: https://twitter.com/poobslag/
    Discord: https://discord.gg/yU6aurT
    ```

    * Make the video easier to find:
      * Add the video to the 'Turbo Fat Development Diary' playlist
      * Post Youtube link to Twitter, Discord, Reddit
  * Test out the HTML5 release locally; Waterfox works OK (Chrome and FireFox can not run HTML5 games locally.)
  * Perform a 'Weekly Release', as described above.
  * Upload the Windows, Linux, Mac/OSX, Android and HTML5 releases to itch.io.

Announce the release on Discord and Twitter.

# Milestone Releases

Milestone releases are less frequent and involve some extra steps.

  * Before the release, try out the game on different target platforms.
  * Perform a 'Monthly Release', as described above. Use a round version number like 'v0.1100'
  * Update the screenshots in the `/img` folder.
  * Update the screenshots and cover image on itch.io.
  * Back up the code ([.zip](https://github.com/Poobslag/turbofat/archive/main.zip)) and resources to google drive.
  * Back up the code and resources to a thumb drive.
  * Back up the lore and design docs.
  * Spend the following week [refactoring](https://github.com/Poobslag/turbofat/wiki/Refactoring-Week).

# Configuring your system to export

## Exporting to Windows

1. Install [Gnu On Windows](https://github.com/bmatzelle/gow/releases). Turbo Fat's release scripts depend on the unix `zip` command, which must be available on your path. Other 'unix on windows' solutions such as Cygwin should work fine as well.
1. Update your Rcedit path:

   * In the Godot editor, navigate to Editor -> Editor Settings.
   * In the Editor Settings window, navigate to Export -> Windows and set the Rcedit path.
     * Windows: `C:/Program Files/rcedit/rcedit-x64.exe`

## Exporting to Android

### Installation

The steps in the Godot documentation for [Exporting for Android](https://docs.godotengine.org/en/stable/getting_started/workflow/export/exporting_for_android.html) indicade two options: installing the Android SDK using Android Studio version 4.1 or later, or using the command line tools.

The Android Studio instructions are out-of-date and difficult (or possibly impossible) to follow. They indicate non-existent menus such as `Tools > SDK Manager`, and non-selectable versions such as `Android SDK Build-Tools version 30.0.3`. It is possible there is a way to repair Android Studio to make these menu items and versions available, but it is easier to just use the command line tools.

### Install OpenJDK 11

Deceptively, Godot's Android SDK installation instructions are listed before the OpenJDK 11 instructions. However, Android Studio's command line tools error out if you do not have a JDK installed. You must actually install OpenJDK 11 before installing the Android SDK.

### Download and install the Android SDK

The Android SDK installation instructions incorrectly indicate indicate `To open the SDK Manager from Android Studio, click Tools > SDK Manager`. These instructions are incorrect. The SDK can instead be launched from the Android Studio launcher under `Configure > SDK Manager`.

### Create a debug keystore and release keystore

Exporting to android requires the creation of certificates and keystore files which are stored in a `/secrets` folder. This folder contains keystores and passwords and cannot be kept in version control.

1. Generate a debug keystore:
    ```
    keytool -genkeypair \
     -keystore secrets/debug.keystore -keyalg RSA -validity 9999 \
     -alias androiddebugkey -keypass android \
     -storepass android \
     -dname "CN=Android Debug,O=Android,C=US"
    ```
1. Generate a release keystore:
    ```
    keytool -genkey -v \
     -keystore release.keystore -keyalg RSA -keysize 2048 -validity 10000 \
     -alias poobslag
    ```
    For the keystore properties, I used `CN=Aaron Pieper, OU=Poobslag Software, O=Poobslag Software, L=Clifton, ST=VA, C=US`

### Setting it up in Godot

Exporting to Android requires changing some settings in the Godot editor.

1. Update your ADB path:

   * In the Godot editor, navigate to Editor -> Editor Settings.
   * In the Editor Settings window, navigate to Export -> Android and set the Adb path.
     * Windows: `c:/Users/<username>/AppData/Local/Android/Sdk/platform-tools/adb.exe`

1. Update your OpenJDK Jarsigner path:

   * In the Godot editor, navigate to Editor -> Editor Settings.
   * In the Editor Settings window, navigate to Export -> Android and set the Jarsigner path.
     * Windows: `c:/program files/Eclipse Adoptium/jdk-11.0.13.8-hotspot/bin/jarsigner.exe`

1. Update your Android SDK path:

  * In the Godot editor, navigate to Editor -> Editor Settings.
  * In the Editor Settings window, navigate to Export -> Android and set the Android Sdk path.
    * Windows: `c:/Users/<username>/AppData/Local/Android/Sdk`

### Troubleshooting

#### The .apk won't install

Additional diagnostic information can be obtained by running adb directly:
```
C:/Users/Aaron/Appdata/Local/Android/Sdk/platform-tools/adb.exe install export/android/turbofat-android-v0.0618.apk
```

Make sure to monitor Godot's console output when generating the .apk. Important warning and error messages are logged to the console which are not relayed to the UI.

#### 'apksigner' returned with error #1

No additional diagnostic information is available.

Uninstall OpenJDK 11 and Android Studio (if it is installed). Delete all files from `%USER_HOME%\appdata\Local\Android\Sdk`. Repeat the installation instructions listed above.

This removes older versions of Android SDK packages. The apksigner can fail if you have older build-tools versions installed.

## Generating export presets

The `export_presets.cfg` file contains keystore passwords and cannot be kept in version control. Run the `generate_export_presets.sh` shell script to generate the `export_presets.cfg` file. If you need to share changes to your `export_presets.cfg` file with other developers, modify the `export_presets.cfg.template` file.
