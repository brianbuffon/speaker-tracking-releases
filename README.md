# Speaker Tracking releases

[Download the latest release](https://github.com/brianbuffon/speaker-tracking-releases/releases/latest)

This repository hosts app downloads and signed update feeds. The development project, clips, diagnostics and calibration are not stored here. Runtime control scripts and the Sparkle license are included inside the app as required to run it.

## Install once

1. Download the full ZIP ending in **-Intel.zip** or **-AppleSilicon.zip** for your Mac. The `.app.zip` files and appcast XML files are used by the updater.
2. Quit the older app, extract the whole download, and run **Install Speaker Tracking.command**.
3. Open the installed copy from your home folder’s **Applications** folder, or add that copy to the Dock. Reuse your existing HeadONE/Python setup; keep the folder where that setup completed. For a new Mac, follow START HERE.txt in the download.

## Future updates

The installed app checks at launch and periodically while HeadONE is disconnected. You can also choose **Speaker Video Check → Check for Updates**. Approve the update when convenient; downloading, verification, installation and relaunch are handled by the app.

Update installation waits for the controller session to end. Updates preserve the saved calibration and Python setup, and never reconnect HeadONE or engage Tracking automatically. Reconnect and verify the saved center/range as usual before operation.

Requires macOS 12 or later. The app is locally signed, not notarized; macOS may require **Privacy & Security → Open Anyway** for the initial installation. Update packages and feeds are separately signed.
