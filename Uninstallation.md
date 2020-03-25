## Uninstallation Instructions

1. Open Terminal
2. Close all audio applications
3. Run `sudo rm -R /Library/Audio/Plug-Ins/HAL/BlackHole.driver`
4. Run `sudo launchctl kickstart -kp system/com.apple.audio.coreaudiod`

OR

1. Delete `BlackHole.driver` from `/Library/Audio/Plug-Ins/HAL/` 

NOTE: `~/Library` and `/Library` are not the same folder.

2. Restart computer