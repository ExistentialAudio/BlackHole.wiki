It is possible to run multiple versions of BlackHole simultaneously with minor modifications. 

### 1. Change UIDs
In `BlackHole.h` change the following UID to a different `string`.

```
#define    kBox_UID            "BlackHole_UID"
#define    kDevice_UID         "BlackHole_UID"
#define    kDevice_ModelUID    "BlackHole_ModelUID"
```

Each version of BlackHole needs to have a unique UID. In theory there is no limit to the number of versions that can be run simultaneously. 

### 2. Modify

Make any additional modifications to the driver such as [number of channels](https://github.com/ExistentialAudio/BlackHole/wiki/Change-the-Number-of-Channels) or [driver latency](https://github.com/ExistentialAudio/BlackHole/wiki/Adjust-Driver-Latency). 

### 3. Build

[Build driver in Xcode](https://github.com/ExistentialAudio/BlackHole/wiki/Build-with-Xcode)

### 4. Install

Changed the name of `BlackHole.driver` to something unique such as `Blackhole2ch.driver`.

Copy `.driver` to `Library/Audio/Plug-Ins/HAL/`.

Restart CoreAudio with terminal command `sudo launchctl kickstart -kp system/com.apple.audio.coreaudiod`.