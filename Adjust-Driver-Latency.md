If you are dealing with a high channel count you may want to modify the driver latency for more stability. Latency is measured in frames or samples. By default the driver latency is set to `0` but could theoretically be set to any number. To calculate the latency in seconds divide `LATENCY_FRAME_SIZE` by the current sample rate. For example `1024` frames latency divided by a sample rate of `48000` is `0.0213` seconds or `21.3` milliseconds. Driver latency is in addition to any buffer size used by your DAW. 

## Instructions
### 1. Modify code

In `BlackHole.c` change `LATENCY_FRAME_SIZE` to the desired driver latency in samples. 

`#define    LATENCY_FRAME_SIZE    0`

### 2. Build and Install

[Build with Xcode](Build-with-Xcode)

## Help us improve our tutorials

Was anything in this guide unclear, or is there another BlackHole setup you’d like us to cover? [Share your feedback or request a tutorial](https://forms.gle/uMg4Ld6dEY3zMu778).

Your suggestions help us improve our guides and plan future tutorials.