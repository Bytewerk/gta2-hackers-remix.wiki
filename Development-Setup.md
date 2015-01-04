This mod uses a total of three IDEs for different purposes. This page describes how to get all of them up and running, so you can start hacking immediatelly.

### Common Setup Steps
No matter what part of the mod you'll be developing, it is necessary that you do this first:
* Install `git` on Linux or [Github for Windows](http://windows.github.com/)
* Clone the source code:
`git clone https://github.com/Bytewerk/gta2-hackers-remix.git`


### Code::Blocks with SDL2
#### Why?
#### Setup

### AutoIt3
#### Why?
To make this mod happen, we need to set up and control (that is, automating GUI clicking) the network lobby of up to 6 instances of GTA2.exe in the background. We also need to change the GTA2 registry entries and do lots of other Windows-API-spcific stuff to merge all GTA2 windows into one big window.

[AutoIt3](http://autoitscript.com) abstracts the Windows API to a perfectly documented scripting language (press `F1` for help in SciTE). We don't need to install a big IDE like Visual Studio, and while AutoIt3 is not open source for [valid reasons](http://www.wikivs.com/wiki/Autohotkey_vs_AutoIt_v3), it is freeware.

#### Setup
* Grab and install the latest [AutoIt3](https://www.autoitscript.com/site/autoit/downloads/) and (only on Windows, as it doesn't work in *Wine*) their [advanced  SciTE Editor](https://www.autoitscript.com/site/autoit-script-editor/downloads/)
* Start up AutoIt3's SciTE editor and begin hacking on the .au3 files
* Start `splitscreen_mod.au3` / `meta.au3` (post-alpha branch) to run the mod (or press `F5` when the file is open)

### Visual Studio 2013
#### Why?
#### Setup