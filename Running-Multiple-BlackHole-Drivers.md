It is possible to run multiple versions of BlackHole simultaneously with minor modifications. 

In `BlackHole.h` change the following UID to a different `string`.

```
#define                             kBox_UID                            "BlackHole_UID"
#define                             kDevice_UID                         "BlackHole_UID"
#define                             kDevice_ModelUID                    "BlackHole_ModelUID"
```

Each version of BlackHole needs to have a unique UID and in theory there is no limit to the number of versions that can be run simultaneously. 

Make any additional modifications to the driver such as number of channels. 

Build the driver.

Changed the name of `BlackHole.driver` to something unique such as `Blackhole2ch.driver`.
Copy `.driver` to `Library/Audio/Plug-Ins/HAL/`.
Restart CoreAudio with terminal command `sudo killall coreaudiod`.