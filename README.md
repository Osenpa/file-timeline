<img src="images/icon.png" width="96" height="96" alt="File Timeline icon">

# File Timeline

File Timeline by Osenpa is a Windows app that keeps a history of what happens in the folders you choose. It notes files that were added, changed, renamed, moved or removed. So you can look up where a file went, or what it was called before.

[Get File Timeline from the Microsoft Store](https://apps.microsoft.com/detail/9N3M01ZCX7DD?cid=github-filetimeline) | [Product page](https://osenpa.com/file-timeline) | [Guides](https://osenpa.com/guides)

![Recent changes in the watched folders](images/activity.png)

## What you can do with it

Search by an old name to find a file that has a new one now. If the app can confirm where the file is, it shows the place and can open the folder.

![A search that finds a moved and renamed file](images/search.png)

Open an entry to see the previous and the current location.

![The previous and the current location of a moved file](images/moved-file.png)

Recent changes are one click away, in a small panel beside the Windows clock. Closing the panel does not stop the recording. Choose Pause for that.

## What it does not do

It only knows what happened after you started watching a folder.

It is no backup. The app stores names, paths and times. It does not read the contents of your files and keeps no copies, so it cannot bring back a deleted file.

It watches folders on local NTFS drives only.

## Free trial and price model

The trial runs for seven days from the first folder you watch, also while the recording is paused or the app is closed. After that, File Timeline is a one-time purchase in the Microsoft Store. There is no subscription and no Osenpa account.

## Questions

### How long is the history kept?

30 days. You can set it from four hours to 90 days. Clearing the history does not touch your files.

### Does anything leave my PC?

The history does not. The Microsoft Store handles the trial, the purchase and updates.

### Can Windows do this alone?

Partly. The Event Viewer can log file access once you have set up auditing. [This guide](https://osenpa.com/guides/audit-folder-changes-windows-11-event-viewer) compares both ways, and [this one](https://osenpa.com/guides/find-renamed-moved-files-windows) is about finding a renamed or moved file.

## Requirements

Windows 10 version 2004 or later, or Windows 11, on an x64 PC. The interface is available in 12 languages.

## Help and bug reports

Write to support@osenpa.com, or [open an issue](https://github.com/Osenpa/file-timeline/issues) here. Say what kind of change was missing or wrong in the history. Issues are public, so hide private names and paths in a screenshot.

Changes in each version are in the [release notes](https://osenpa.com/releases). What the app does online is on the [network and data page](https://osenpa.com/network-and-data).

File Timeline is closed-source. This repository holds its description, pictures and issue tracker, and no source code. The app itself is in the Microsoft Store.

Also by Osenpa: [Folder Rules](https://github.com/Osenpa/folder-rules) moves or renames new files by rules you set. [All 11 apps](https://github.com/Osenpa)

Publisher: [Osenpa](https://osenpa.com). All rights reserved.
