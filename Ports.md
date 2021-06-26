**Daedalus** is an established open-source Nintendo 64 emulator for Windows and PSP. As this project hasn't been touched for some time, some of us have gotten together and started work on reviving this little community mostly focusing on the PSP to start with and then moving to other platforms.

Daedalus created in 2006 by a certain StrmnNmrn , then taken over in 2008 by a team of developers until 2014, the Nintendo 64 emulator for PlayStation Portable.

## PSP

| ![Game list](https://github.com/DaedalusX64/daedalus/blob/3f3df57f9ccc67ebca222ddb71f1189692c4e5f6/Source/SysPSP/Resources/eboot_icons/icon0.png) |  DaedalusX64 PSP                               |
| ------------------------------- | ---------------------------- |
| __Latest Version__ | [1.1.8](https://github.com/DaedalusX64/daedalus/releases/download/1.1.8/DaedalusX64_1_1_8.zip)  |
| __Active__ | ✓ |
| __Homepage__                       | [DaedalusX64 Github](https://github.com/DaedalusX64/daedalus)             |
| __Maintainer__                      | DaedalusX64 Team                     |
| __Source Code__ | [Github](https://github.com/DaedalusX64/daedalus/releases) |

## PSVita port

![BG](https://github.com/rdx-O/daedalus/blob/223c938b2f4b0b10ca8d693ecef54dcdab313d69/Pic/bg.png)

DaedalusX64-vitaGL is a port of DaedalusX64 to PSVITA/PSTV. DaedalusX64 was an experimental Nintendo 64 emulator for Linux/PSP whose target was speed over accuracy. From the original codebase of this emulator, we're building a new N64 Emulator whose target will be best compatibility possible without sacrificing speed.

| **PSVita Version of Daedalus** |                                 |
| ------------------------------- | ---------------------------- |
| __Name__       | DaedalusX64-vitaGL  |
| __Latest Version__ | [0.6](https://www.psx-place.com/resources/daedalusx64-vitagl.926/download?version=1861)  |
| __Active__ | ✓ |
| __Homepage__                       | [VitaDB](https://vitadb.rinnegatamante.it/#/info/549)             |
| __Maintainer__                      | Rinnegatamante                     |
| __Source Code__       | [Github](https://github.com/Rinnegatamante/DaedalusX64-vitaGL/releases/tag/Stable) |

**Compatibility**

[DaedalusX64-vitaGL Compatibility List](https://daedalusx64.rinnegatamante.it/)

**Screenshot**
![Screenshot](https://github.com/rdx-O/daedalus/blob/223c938b2f4b0b10ca8d693ecef54dcdab313d69/Pic/2020-05-01-141200.png)
![Screenshot](https://github.com/rdx-O/daedalus/blob/223c938b2f4b0b10ca8d693ecef54dcdab313d69/Pic/2020-12-14-123936.png)

**Features**

- Working savestates
- Native resolution (960x544) with MSAA 4x
- Native support to dual analogs
- vFlux implementation
- High Res texture packs support
- Bilinear filtering
- ARM DynaRec
- Audio support (synchronous and asynchronous)
- Rumble Pak support (with support to controllers rumbling on PSTV) and Controller Pak support
-Support for multiple controllers on PSTV
- Multilanguage support
- Auto updater and compatibility list downloader
- Several more features
- Support for launching roms over the net (webservers)

**Build Instructions**

You need to have vitaGL compiled with `HAVE_SBRK=1 NO_DEBUG=1 HAVE_UNFLIPPED_FBOS=1` in order to properly compile DaedalusX64.<br><br>

You can compile DaedalusX64-vitaGL with:
```
mkdir daedbuild
cd daedbuild
cmake ../Source
make
```

**Credits**

All the original DaedalusX64 developers

xerpi for the original Vita port

m4xw for the help sanitizing PIF code

MasterFeizz for the ARM DynaRec

TheFloW & cmf028 for their contributions to the DynaRec code

Salvy & frangarcj for several improvements and bugfixes

Inssame for some additions to the UI code

That One Seong & TheIronUniverse for the LiveArea assets

withLogic for the high-res preview assets

Rob Scotcher for the DaedalusX64 logo image

## PS2 port
![logo](https://github.com/rdx-O/daedalus/blob/223c938b2f4b0b10ca8d693ecef54dcdab313d69/Pic/logo.png)

DaedalusX64 (PS2 Port) - A early PoC Port of Daedalus-PS2 (nintendo 64 emulator)
| **PS2 Version of Daedalus** |                                 |
| ------------------------------- | ---------------------------- |
| __Name__       | DaedalusX64 port  |
| __Latest Version__ | [1.1.8 r2](https://drive.google.com/uc?id=1TSn-vzbCllDq0gHNvEraDovIDiamTeNd&export=download)/[Alpha](http://www.mediafire.com/file/jzohessxbo2bhuf/daedalusps2.zip/file)  |
| __Active__ | ✓ |
| __Homepage/Forums__                       | [PS2-Home](https://www.ps2-home.com/forum/viewtopic.php?t=8523&__cf_chl_jschl_tk__=7990ba1a1c2c2daf701c921354623fc31284ed9b-1624246450-0-ASXPoGwABmhVEq58vvy670JOrTBk1sVnp03UGCNMZFnBxQmZVe6dkDvmVXQRhxgkXWmJBnifEre7UQ6XBlcAWgayLYWa0tnsP_i6UGTlfF3lUyhtO9grpCTXG4I1c6XvRpNZXw6asT9OAuRJOeCtevtHVTvJ2nS2haKwLHxPOmZvm3uFsjROEE9PWnt3zo7uPertDr-GWom88QsXJQwp1Jmn3sAkFGU_6FhmqlnRkvFZnUWjLj516_HGFKiTUH5S2_wE3UBVzgm8u8ne4Q7ilNLZvg5gKl4L06lDZbnLivj_pe4Fv5yWXWllfSJ6AvXR9VoVRG8RvF29p_rKtE7fHnOSII_vkwvo8qeNbLVEupU6KHdY9JpOoxHFoh1JVSfSpN88ktQHApvIbrA8uc_0mGGuJeGKpjXGZOP8X47Ybx6q0yOrea7my4cWd4FrHoq2vEmbUavGZ8fauekPp-vWOQTpkoh1UF4mD-qmh5G9wQWH)/[PSX-Place](https://www.psx-place.com/threads/n64-emulation-on-ps2-a-discussion-about-a-possible-structure-release-alpha-beta-test.21439/page-4#post-252510)            |
| __Maintainer__                      | belek666                     |
| __Source Code__ | [Github](https://github.com/uyjulian/daedalus)/[Github](https://github.com/belek666/daedalus)

**Note** : This emulator is still in Alpha stage (not even BETA), so do expect bugs and issues. -- It's been reported that many games still don't work at all.

**__UPDATE__**
![SM64](https://github.com/rdx-O/daedalus/blob/223c938b2f4b0b10ca8d693ecef54dcdab313d69/Pic/Daedalusx64ps2.png)
ported Daedalus to PS2 with dynarec enabled and without sound play get around 20 - 30 fps in Mario 64. With optimization like using vu0 for matrices/vertices calculation, move renderer on vu1, sound on iop and should be more. But problem with distorted graphics, hard to find.

**__INSTRUCTIONS__**

1.Put files/folders on root directory of mass (USB HDD) -- in other words the files should be on the root of your USB HDD, and all the sub-folders on the root of the drive -- so the `Roms` folder is also on the root of the USB HDD: `mass:/Roms/`
![daedalusx64ps2](https://github.com/rdx-O/daedalus/blob/223c938b2f4b0b10ca8d693ecef54dcdab313d69/Pic/daedalusps2.png)

2.Launch `Daedalus.elf` from the following path using uLE: `mass:/Daedalus.elf`

3.Looks for roms in `mass:/Roms `directory (of course you should have already copied some N64 ROMS (games) into that folder.

4.Read the `readme.txt` for more details on how Emulator works and it's button mapping and etc.

**Compatibility**

_Reported Games_

- [GoldenEye 007](https://www.psx-place.com/threads/n64-emulation-on-ps2-a-discussion-about-a-possible-structure-release-alpha-beta-test.21439/page-2#post-216885) - Doesn't Boots
- [Star Fox 64](https://www.psx-place.com/threads/n64-emulation-on-ps2-a-discussion-about-a-possible-structure-release-alpha-beta-test.21439/page-2#post-216885) - Doesn't Boots
- [The Legend Of Zelda : Majora's Mask](https://www.psx-place.com/threads/n64-emulation-on-ps2-a-discussion-about-a-possible-structure-release-alpha-beta-test.21439/page-2#post-216885) - Doesn't Boots
- [Super Mario 64](https://www.psx-place.com/threads/n64-emulation-on-ps2-a-discussion-about-a-possible-structure-release-alpha-beta-test.21439/#post-216673) - Boots
- [Ridge Racer 64](https://www.psx-place.com/threads/n64-emulation-on-ps2-a-discussion-about-a-possible-structure-release-alpha-beta-test.21439/page-2#post-217079) - Boots

**Known Bugs**

- Lots of bugs and issue, this is an initial Proof-of-Concept (may never get better)
- No Sound
- Distorted Graphics in many games (if they boot)
- Most games will not work or contain serious issues
- Many other things

[DaedalusX64 PS2 Port Bugs](https://www.psx-place.com/threads/daedalus-x64-bug-reports.27281/)

## 3DS port
![daedalusgif](https://github.com/rdx-O/daedalus/blob/223c938b2f4b0b10ca8d693ecef54dcdab313d69/Pic/Daedlausx.gif)

**DaedalusX64 3DS** is a Nintendo 64 emulator for the 3DS. Although it is still in its early stages, it is already doing very well. With a New3DS you will be more successful

| **3DS Version of Daedalus** |                                 |
| ------------------------------- | ---------------------------- |
| __Name__       | DaedalusX64-3DS  |
| __Latest Version__ | [Beta 0.2](https://github.com/masterfeizz/DaedalusX64-3DS/releases/tag/v0.2)  |
| __Active__ | ! |
| __Forums__                       | [GBATemp](https://gbatemp.net/threads/release-daedalusx64-n64-emulator.562195/)            |
| __Maintainer__                      | masterfeizz                     |
| __Source Code__ | [Github](https://github.com/masterfeizz/DaedalusX64-3DS/releases/tag/v0.2) |

**__Instructions__**

Download and extract the `Daedalus.zip` to the root of your sd card.
Place your ROM files in `sdmc:/3ds/DaedalusX64/Roms/`

**Compatibility**

![SM64](https://github.com/rdx-O/daedalus/blob/223c938b2f4b0b10ca8d693ecef54dcdab313d69/Pic/DX643DS.png)
![SM64](https://github.com/rdx-O/daedalus/blob/223c938b2f4b0b10ca8d693ecef54dcdab313d69/Pic/DX643DS1.png)
![SM64](https://github.com/rdx-O/daedalus/blob/223c938b2f4b0b10ca8d693ecef54dcdab313d69/Pic/DX643DS2.png)

There are currently no options, but at least there are savestates. Super Mario 64 runs almost at full speed on a New3DS and there are only a few graphical errors and rarely cracking sound. Stereoscopic 3D is available, but it deteriorates the performance.

[Daedalusx64-3DS Compatibility List](https://wiki.gbatemp.net/wiki/DaedalusX64_3DS_Compatibility_List)

[DaedalusX64-3DS Compatibility List (Unofficial)](https://docs.google.com/spreadsheets/u/0/d/1NHMqLrprQdA6P37vmIQvR2pNKriYxCiBzuOfB-a6O7c/htmlview#gid=0)

**Changelog**

Beta 0.2:

- Ability to launch new ROMs without re-launching the emulator
- Options to disable audio (speedup) and frameskip
- Renderer enhancements
- Dynarec enhancements

Beta 0.1

- Initial release with dynarec

**__Credits__**

cmf028: Major contributer of the ARM DynaRec code


TheFloW: Contributions to the DynaRec code

kreationz, salvy6735, Corn, Chilly Willy: Original DaedalusX64 code

Wally: Optimizations, improvements and ports

z2442: Compilation improvements and updating, optimizations

mrneo240: Optimizations, compilation help

TheMrIron2: Optimizations, wiki maintenance

MrHuu: Icon, banner

# Thanks
[Custom protocol resources](https://www.customprotocol.com/vita-3ds-emulation-nintendo-64-avance-grands-pas-daedalusx64/)

[Wiidatabase resources](https://wiidatabase.de/3ds-downloads/emulatoren/daedalusx64-3ds/)

[PS2-Home](https://www.ps2-home.com/forum/viewtopic.php?t=8523)

[PSX-Place](https://www.psx-place.com/threads/daedalus-x64-n64-emulator.30222/)

Provide for Information and Screenshots.


