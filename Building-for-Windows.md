## Prerequisites
---

- Windows Vista or higher, 64-bit version. 
- [Visual Studio 2013 - with Update 4](http://www.microsoft.com/visualstudio/eng/downloads)
  - Update 3 can be found [here](http://www.visualstudio.com/en-us/downloads/download-visual-studio-vs#DownloadFamilies_5)
  - You may use the free Community edition: ([net install](http://go.microsoft.com/?linkid=9863608) and/or [ISO](http://go.microsoft.com/?linkid=9863609))
  - Dolphin does not require any of the optional packages offered by the Visual Studio 2013 installer, you may uncheck them all. 
- Git is integrated into Visual Studio, and as such an external client is not required. However, you'll probably want one anyways for better control. [Git Extensions](http://code.google.com/p/gitextensions/downloads/list) (check MsysGit in the installer, and select "Run Git from the Windows Command Prompt") or [the official git commandline package](http://git-scm.com/download/win) are recommended, although any other Git tool should work.
  - If you get issues with scmrev.h, add the directory containing git to the PATH environment variable (and logoff/login or otherwise refresh the PATH variable in use). 

## Get & Build Dolphin
---

### Cloning (with Git Extensions)

1. Open Git Extensions and select Clone repository. 
2. Enter repository URL as it appears on the [Github project page](https://github.com/dolphin-emu/dolphin)
3. Click Clone to start downloading.
4. Protip: Enable NTFS compression on the root of your source directory.

### Building

1. Open Source/dolphin-emu.sln.
2. Select the target you'd like to build. ![Target Example](http://wiki.dolphin-emu.googlecode.com/git/build/vs2013-build-configuration.png)
3. Press F7 or choose Build > Build Solution from the menu bar. 


## Keeping up to date
---

When you want to update to the latest revision:

### Git Extensions

1. Right click the dolphin-emu folder and choose Git Extensions -> Pull
2. Make sure you are pulling from "origin" and click Pull. 


### Visual Studio

1. Go to the Team Explorer window and choose Pull.

![VS Pull Example](http://wiki.dolphin-emu.googlecode.com/git/build/vs2013-git-pull.png)