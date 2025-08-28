# Adding an app to beery app store
First of all [create a fork of beery](https://github.com/Forbirdden/beery/fork), then edit repos.json file  and finally, [make a pull request](https://github.com/Forbirdden/beery/pulls)
## Example json record
```json
          {
            "owner": "minceraftpro228", //*
            "repo": "mylauncher", //*
            "display_name": "MincLauncher",
            "back_color": "ffffff",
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
### Do i need back_color?
You do, if, for example your app icon looks goofy in dark theme

<img width="244" height="83" alt="image" src="https://github.com/user-attachments/assets/16fcbebc-75c9-42ee-8dfd-c8c8375b2cd2" />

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
### Example
#### These files DON`T need an OS override:
```
app_linux.appimage
app_darwin.dmg
app_win.exe
``` 
#### These files DO need an OS override:
```
app_x86.appimage
app_darwin_arm64.dmg
app_w10_w11.zip
``` 
## Real example
### GitHub releases
![image](https://github.com/user-attachments/assets/1ca7bb71-13ea-41a8-8c47-dc448a0b56d1)
### beery
![image](https://github.com/user-attachments/assets/36b53d0e-44e0-4b0b-99e4-da10f455c39f)
### repos.json
```json
        {
            "owner": "aiko-chan-ai",
            "repo": "DiscordBotClient",
            "icon": "https://raw.githubusercontent.com/aiko-chan-ai/DiscordBotClient/refs/heads/electron-v3/AppAssets/DiscordBotClient.png",
            "os_overrides": {
                "linux": "LINUX",
                "arm64.dmg": "MACOS ARM64",
                "x64.dmg": "MACOS",
                "win": "WINDOWS"
            }
        }
```















