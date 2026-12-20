# Hunter RTG 1.1 – Installation Guide

Hunter RTG is a graphics card version of *Hunter* (Activision, 1991) for AmigaOS 3.x.
The installer builds it from your own copy of the game. The package itself contains
no part of the original game.

## Requirements

- AmigaOS 3.x with a 68020 or better
- A graphics card with Picasso96 or CyberGraphX
- The file **Disk.1** from a WHDLoad install of Hunter (German drawer `HunterDe` or
  English drawer `HunterEn`)
- Commodore Installer (part of AmigaOS 3.x)
- About 700 KB of free space

## Step by step

**1. Open the package.** Unpack `Hunter-Install` and open the drawer. Double-click
**Install**.

![Hunter-Install drawer](img/01_drawer.png)

**2. Installation mode.** Keep *Intermediate User* and click **Proceed With Install**.

![Installation mode](img/02_mode.png)

**3. Installation options.** Keep *Install for Real* and click **Proceed**.

![Installation options](img/03_options.png)

**4. Language.** Choose the version of Hunter that you own: **Deutsch** or
**English**. Click **Proceed**.

![Language selection](img/04_language.png)

**5. Information.** The installer tells you which Disk.1 it needs. Click **Proceed**.

![Introduction](img/05_intro.png)

**6. Destination.** Select where Hunter should go. The installer creates a new drawer
named `Hunter` there. Example: `Games:` → `Games:Hunter`. Click **Proceed**.

![Destination drawer](img/06_destination.png)

**7. Disk.1.** Go to the drawer of your WHDLoad install (e.g. `HunterEn`), click
**Disk.1** and then **Proceed**. Disk.1 is only read, never changed.

![Selecting Disk.1](img/07_disk1.png)

**8. Check.** The installer identifies your Disk.1 and shows the destination.
Click **Proceed**. It now creates the game files. This takes a few seconds.

![Version found](img/08_found.png)

**9. Done.** Click **Proceed** twice to close the installer.

![Installation finished](img/09_done.png)

## Starting the game

Open the new drawer `Hunter` and double-click the **Hunter** icon.

![Installed drawer](img/10_installed.png)

Screen mode, view distance, edge smoothing and other options are under **Settings**
in the main menu.

![Main menu](img/11_mainmenu.png)

## Problems

| Message | What to do |
|---|---|
| *The selected file is not a known Disk.1 of Hunter.* | Select the file `Disk.1` from a WHDLoad install of Hunter. Other images or the Skid Row disk are not supported. |
| *The selected Disk.1 belongs to the German/English version …* | The language you chose does not match your Disk.1. Start the installer again and choose the other language. |
| *The game files could not be created (error …)* | Check the free space on the destination and that Disk.1 is not damaged. |

From the Shell, you can also create the game files without the installer:
`HunterPatch <Disk.1> TO <drawer>`
