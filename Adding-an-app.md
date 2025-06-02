# Adding an app to beery app store
First of all [create a fork of beery](https://github.com/Forbirdden/beery/fork), then edit repos.json file  and finally, [make a pull request](https://github.com/Forbirdden/beery/pulls)
## Example json record
```json
          {
            "owner": "minceraftpro228", //*
            "repo": "mylauncher", //*
            "display_name": "MincLauncher",
            "icon": "https://minceraftpro228.com/icon.png", //Make sure that image URL ends in .png, .jpg, .ico etc... 
            "os_overrides": {
                "launcher_portable_windows_amd64.exe": "WINDOWS P",
                "launcher_windows_amd64.msi": "WINDOWS",
                "launcher_portable_windows_arm64.exe": "WINDOWS ARM64 P",
                "launcher_windows_arm64.msi": "WINDOWS ARM64",
                "launcher_portable_windows_x86.exe": "WINDOWS X32 P",
                "launcher_windows_x86.msi": "WINDOWS X32",
                "launcher_intel_macos.dmg": "MACOS",
                "launcher_applesilicon_macos.dmg": "MACOS ARM64"
            }
```
//* - REQUEIRD FIELD
### Do i need OS overrides?
#### Yes, if your app have:

32-bit version

ARM64 version (or other arm-like)

Apple Silicon version 

Other arch version

Portable version (no installer)

Any version with file extension that is NOT in this list:

```
EXE
MSI
MSIX
APPINSTALLER
DEB
RPM
APPIMAGE
FLATPAK
PKG
DMG
```
Or don`t have any of these words in file name:
```
linux
lin
windows
win
mac
osx
darwin
```














