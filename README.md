# LPFR APP Window

The Faro approach map on the ground radar.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/LPFR-APP-Window/releases/latest) · [Manual in PDF](manual/LPFR-APP-Window-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/LPFR-APP-Window/total?label=downloads)

![LPFR APP Window](images/lpfr-app-window.png)

## Install and use, in short

1. Download [`LPFR-APP-Window-Quick.exe`](https://github.com/pmlgdfp/LPFR-APP-Window/releases/latest/download/LPFR-APP-Window-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. The window appears on the radar. Type `.LFRAPP` and press <kbd>Enter</kbd> to close it or open it again.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

The **APP window** shows, inside the ground radar, the aircraft around Faro.

### What it is for

- See who is on final without changing the screen.
- Assume, transfer or assign the stand from there.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/LPFR-APP-Window/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`LPFR-APP-Window-Quick.exe`](https://github.com/pmlgdfp/LPFR-APP-Window/releases/latest/download/LPFR-APP-Window-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`LPFR-APP-Window-Setup.exe`](https://github.com/pmlgdfp/LPFR-APP-Window/releases/latest/download/LPFR-APP-Window-Setup.exe) | Normal. Installer where you choose the folder. |
| [`LPFR-APP-Window.zip`](https://github.com/pmlgdfp/LPFR-APP-Window/releases/latest/download/LPFR-APP-Window.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`LPFR-APP-Window.dll`](https://github.com/pmlgdfp/LPFR-APP-Window/releases/latest/download/LPFR-APP-Window.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **LPFR-APP-Window-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **LPFR APP Window** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **LPFR-APP-Window-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **LPFR-APP-Window-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **LPFR-APP-Window.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Lines of the settings

Only by hand. The quick way and the installer already add them.

This way the APP window of Ground Radar stays closed at Faro.

| File | Where | What to type |
|---|---|---|
| `GRpluginSettingsLocal.txt` (Ground Radar folder) | At the bottom | `[LPFR]` `Window_APP=1,0` |

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **LPFR-APP-Window.dll**.
3. Click **LPFR APP Window** in the list at the top. Below it, move the displays where you want to see it (for example, **Ground Radar display**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **LPFR-APP-Window-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **LPFR-APP-Window-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **LPFR APP Window**, press **Unload** and delete the file. EuroScope goes back to what it was.

## The window

### The APP window

![The APP window](images/lpfr-app-window-numbered.png)

| No. | What it is |
|---|---|
| **1** | **-** and **+** zoom. **X** closes. |
| **2** | Label: click the callsign to open the menu. Drag to move it. |
| **3** | Map: drag to move, mouse wheel to zoom. |
| **4** | Pull to change the size. |

### The menu of the flight

| What you see | Meaning |
|---|---|
| **Assume / Refuse** | Assume, or refuse what is being handed to you. |
| **Trans ...** | Transfer to the next unit. |
| **Man Tfr** | Choose to whom you transfer. |
| **Free** | Release the flight. |
| **FPL** | Open the flight plan. |
| **Stand** | Choose the stand. |

## Step by step

### Opening and closing

1. Type `.LFRAPP` and press <kbd>Enter</kbd>. The window appears.
2. Drag the title bar to where you want it.
3. Next time it opens in the same place, open or closed as you left it.

### Assuming an aircraft

1. Click the callsign.
2. Click **Assume**.

### Changing the stand

1. Click the stand, or **Stand** in the menu.
2. Scroll the list with the mouse wheel. Occupied stands tell by whom.
3. Click the one you want. **AUTO** goes back to the automatic choice.

## Commands

| Command | What it does |
|---|---|
| `.LFRAPP` | Opens or closes the window. |
| `.LFRTIDY` | Arranges the windows of the ground radar. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/LPFR-APP-Window/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh LPFR-APP-Window
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
