---
layout: default
parent: K1
title: Homebrew
weight: 2
kofi: https://ko-fi.com/sparklerfish
---


# Kindle 1 Homebrew (Nell)

![Kindle on the Nell launcher screen, with programs numberered: 1 Doom, 2 Frotz, 3 NetHack, 4 Puzzles, 5 Terminal, 6 USB Network](launcher.jpg)

Nell is a Kindle 1 homebrew launcher developed by [sparklerfish](https://ko-fi.com/sparklerfish).  It adds a menu entry for "Homebrew" that can launch programs added to a `/homebrew` directory.

The name Nell comes from _The Diamond Age_ by Nell Stephenson, from which The Kindle 1's original codename, Fiona, is named after a character in.  Nell is the girl who receives Fiona's stolen copy of the Primer, a technologically advanced interactive book.

## Prerequisites

- A Kindle 1 (2007), on firmware 1.2 or 1.2.1
- A computer and USB mini cable

## Installing the Launcher

1. Check your firmware version.
 - Open the menu and go to Settings:

   ![Kindle showing the menu with Settings circled](menu-settings.jpg)
 - Check that the firmware is **1.2** or **1.2.1**.
   
   ![Kindle settings menu with the menu with the firmware version 1.2 circled](firmware.jpg)
 - If it is not, download the [1.2 update from Amazon](https://s3.amazonaws.com/G7G_FirmwareUpdates_WebDownloads/Update_kindle_1.2.bin) and install via the method in step 3, then proceed to step 2.

2. Download [Update_nell_install.bin](https://github.com/KindleModding/Nell/releases/latest/download/Update_nell_install.bin), copy it to the top folder of the Kindle drive, and eject.

   ![Windows file browser showing the nell install copied to the Kindle storage](nell-install.png)

3. Plug in the Kindle's power adapter and ensure it is charging. Go to Menu > Settings > Menu > Update Your Kindle.

   ![Kindle showing the menu with Update Your Kindle circled](update.jpg)

4. Select OK and wait for the update to install.  When the update successfully installs, the Kindle will restart.

   ![Kindle on update success screen with "Restarting Kindle" message](restarting.jpg)

5. The menu will now have a "Homebrew" entry that will open the Nell launcher.

   ![Kindle showing the menu with Homebrew circled](homebrew.jpg)

## Applications

To install an application, extract the folder to the Kindle drive, merging with existing folders.

| Application/README | Download |
|---|---|---|
| [Doom](https://github.com/KindleModding/Nell/tree/main/apps/doom) | [Doom.zip](https://github.com/KindleModding/Nell/releases/latest/download/Doom.zip) |
| [Frotz](https://github.com/KindleModding/Nell/tree/main/apps/frotz) | [Frotz.zip](https://github.com/KindleModding/Nell/releases/latest/download/Frotz.zip) |
| [NetHack](https://github.com/KindleModding/Nell/tree/main/apps/nethack) | [NetHack.zip](https://github.com/KindleModding/Nell/releases/latest/download/NetHack.zip) |
| [Puzzles](https://github.com/KindleModding/Nell/tree/main/apps/puzzles) | [Puzzles.zip](https://github.com/KindleModding/Nell/releases/latest/download/Puzzles.zip) |
| [Terminal](https://github.com/KindleModding/Nell/tree/main/apps/terminal) | [Terminal.zip](https://github.com/KindleModding/Nell/releases/latest/download/Terminal.zip) |
| [USB Network](https://github.com/KindleModding/Nell/tree/main/apps/usbnet) | [USB-Network.zip](https://github.com/KindleModding/Nell/releases/latest/download/USB-Network.zip) |