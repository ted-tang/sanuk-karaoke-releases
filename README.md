# Sanuk Karaoke

Installers and the automatic-update feed for Sanuk Karaoke, a karaoke app for the
family. It plays songs on the TV from a computer, and everyone queues songs from
their phone.

**[Download the latest version](https://github.com/ted-tang/sanuk-karaoke-releases/releases/latest)**,
then pick the file for your computer from **Assets**. Each release lists what's new.

## Windows

1. Download `Sanuk-Karaoke-Setup-X.Y.Z.exe` and open it.
2. Windows may say it protected your PC, because the installer isn't signed.
   Click **More info**, then **Run anyway**. This happens only on the first install.

mpv and FluidSynth come inside the installer. Nothing else to install.

## Mac

1. Download the `.dmg`: `-arm64` for Apple silicon (M1 and later), the other for
   Intel Macs. Open it and drag Sanuk Karaoke to Applications.
2. The Mac build isn't signed yet, so macOS refuses to open it the first time. Open
   **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
3. Install mpv and FluidSynth with [Homebrew](https://brew.sh):
   `brew install mpv fluidsynth`

## Updates

The app checks this page for new versions on its own and downloads them in the
background. A new version installs only when you close the app, never in the middle
of a song. On a Mac, updates install automatically only once the Mac build is
signed; until then, download the new `.dmg` from here.

## About this repository

It holds releases only. The app is built elsewhere and published here by its
release workflow, so please don't add or remove files by hand: installed copies
read `latest.yml` and `latest-mac.yml` from the newest release.
