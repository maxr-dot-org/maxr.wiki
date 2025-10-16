This page describes how to build maxr under Windows using Visual Studio. For other platforms/compilers or general information see [How to build](how-to-build).
Maxr uses [continuous integration workflows](https://github.com/maxr-dot-org/maxr/tree/develop/.github/workflows) which might be more up-to-date that the current document.

# How to build on Windows with Visual Studio

## Prerequires

### Download and install the following tools:

1. _Visual Studio 2013_ or newer. You can use the free community edition. https://www.visualstudio.com/downloads/download-visual-studio-vs
1. _A GIT_ client. We recommend using Sourcetree (http://www.sourcetreeapp.com/) or TortoiseGIT (https://code.google.com/p/tortoisegit/). But any other tool of your choice will do.
1. _Get the maxr source code_. You can use git to download (clone) the maxr source code from the following address: https://github.com/maxr-dot-org/maxr.git (In Sourcetree, click the "Clone / New" button and enter the following information:
![Sourcetree_Clone](https://github.com/maxr-dot-org/maxr/assets/5016428/df335fee-31d0-4e68-bc73-2f1fbe21bd39))

# How to build on Windows with Visual Studio (CMake version)

## Download and install the following tools:

1. _CMake_. Download the binary **Windows Installer** of the **Latest Release**. https://cmake.org/download

    Download the **development** packages of the following libraries, and extract them to a location of your choice (e.g. `C:\libraries`).
   - SDL2-devel https://www.libsdl.org/download-2.0.php
   - SDL_mixer https://www.libsdl.org/projects/SDL_mixer
   - SDL_net https://www.libsdl.org/projects/SDL_net

## Build steps

1. _Run cmake_:
   - Select source directory e.g.` C:\users\mechcommander\Documents\maxr`
   - Select build directory e.g. `C:\users\mechcommander\Documents\maxr\build`
   - Configure (select generator Visual Studio "your version" Win64)
   - Set SDL paths: 
![Cmake_Configure2](https://github.com/maxr-dot-org/maxr/assets/5016428/4a59c51c-9c65-4975-b8dd-bd57a85a2491)
   - Cmake_Configure2
   - Configure again. Now you should see the message "Configuring done". If not, double check the entered SDL paths.
   - Generate
1. Open Visual Studio project located at `C:\users\mechcommander\Documents\maxr\build\maxr.sln`
1. Hit _Build->Build Solution (F7)_
1. You will find the compiled executable at `C:\users\mechcommander\Documents\maxr\build\Debug\maxr.exe` or `C:\users\mechcommander\Documents\maxr\build\Release\maxr.exe`

## Running/debugging your freshly compiled version of maxr

1. In the Solution explorer window right click _maxr_ and select _Set as StartUp Project_
1. Set the correct working directory: Right click _maxr_ again and select _Properties_. Now go to _Configuration Properties->Debugging_ and set the _working directory_ to the data folder. E. g. `C:\users\mechcommander\Documents\maxr\data`
1. You can now start maxr with _Debug->Start Debugging (F5)_ or _Debug->Start without debugging (Ctrl+F5)_
1. Maxr will complain about missing DLLs. Copy the requested files to the directory which contains the maxr.exe. You can find the DLLs along with the libraries you installed in the beginning.

# How to build on Windows with Visual Studio (premake version)

## Download and install the following tools:

1. _premake_. Download the binary **Windows Installer** of the **Latest Release**. https://premake.github.io/download

1. (optional) Retrieve CrashRpt_v.1.4.3_r1645 on https://sourceforge.net/projects/crashrpt/files/

## Build steps

1. Run premake:
- `premake5.exe vs2022 --to=solution/vs2022 --crashRpt_root=CrashRpt_v.1.4.3_r1645`
- or `premake5.exe vs2022 --to=solution/vs2022` if you don't use crash reporter.
1. open solution in solution/vs2022/Maxr.sln

You need internet access to retrieve Nuget's package for the first time when building solution.
