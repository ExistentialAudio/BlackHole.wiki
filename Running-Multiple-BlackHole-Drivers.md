It is possible to run multiple versions of BlackHole simultaneously with minor modifications. 

### 1. Change UIDs

In `BlackHole.c` change the following UID to a different `string`.

```
#define    kBox_UID            "BlackHole_UID"
#define    kDevice_UID         "BlackHole_UID"
#define    kDevice_ModelUID    "BlackHole_ModelUID"
```

Each version of BlackHole needs to have a unique UID. In theory there is no limit to the number of versions that can be run simultaneously. 

### 2. Modify

Make any additional modifications to the driver such as [number of channels](Change-the-Number-of-Channels) or [driver latency](Adjust-Driver-Latency). 

### 3. Build

[Build driver in Xcode](Build-with-Xcode).

### 4. Install

Changed the name of `BlackHole.driver` to something unique such as `Blackhole2ch.driver`.

Copy `.driver` to `Library/Audio/Plug-Ins/HAL/`.

Restart CoreAudio with terminal command `sudo killall -9 coreaudiod`.

## Help us improve our tutorials

Was anything in this guide unclear, or is there another BlackHole setup you’d like us to cover? [Share your feedback or request a tutorial](https://forms.gle/uMg4Ld6dEY3zMu778).

Your suggestions help us improve our guides and plan future tutorials.