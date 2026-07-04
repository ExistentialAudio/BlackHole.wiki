**BlackHole** works by routing your Mac's audio through a _virtual audio device_ instead of your physical speakers or headphones. If you're new to virtual audio routing, this may seem confusing at first, especially if you suddenly stop hearing sound after selecting **BlackHole**.

The good news is that the setup is actually quite simple. Once you understand where your Mac is sending its audio, you'll be able to route system audio to your recording or streaming application in just a few steps. **This guide explains how to send your system audio to BlackHole, what to expect during the process, and how to continue hearing your audio by setting up a Multi-Output Device if needed.**

## Sending your System Audio only to BlackHole

1. Open `System Settings` > `Sound`.
2. Under `Output`, select `BlackHole 2ch` as your Output Device.

![Output](https://github.com/user-attachments/assets/cfda0d5d-39b6-4193-ae52-cb47ffa69c40)

Once selected, all system audio (music, videos, games, browser audio, etc.) will be routed to **BlackHole** instead of your speakers or headphones.

### Common use cases:

* Recording your computer's audio in a DAW or recording software
* Streaming desktop audio to OBS or other streaming software
* Capturing browser audio
* Recording online meetings
* Sending audio into another application for processing or monitoring

Note: Since your Mac is now sending audio to **BlackHole**, you will no longer hear the audio through your speakers or headphones unless you create a [Multi-Output Device](https://github.com/ExistentialAudio/BlackHole/wiki/Multi-Output-Device).

## How to verify it's working

A quick way to confirm that audio is reaching **BlackHole** is to:

* Play music or a YouTube video.
* Open the application receiving audio from **BlackHole**.
* Select `BlackHole 2ch` as its input device.
* Check whether the application's input meter is responding.

If the meter is moving, **BlackHole** is successfully receiving your system audio.

## Why you can't hear anything

This is expected behavior.

**BlackHole** is a _virtual audio device_, not a physical playback device. When it is selected as your Mac's Output Device, audio is sent into the virtual driver instead of your headphones or speakers.

If you need to both hear the audio and capture it, create a **Multi-Output Device** that includes:

* BlackHole 2ch
* Your headphones/speakers

Click [here](https://github.com/ExistentialAudio/BlackHole/wiki/Multi-Output-Device) to learn how to create and configure a Multi-Output Device.

## If you're using headphones or an external audio interface

Such as:

* USB headphones
* Bluetooth headphones
* An external audio interface (Focusrite, MOTU, Universal Audio, etc.)

You'll also need to include that device in your Multi-Output Device. Otherwise, all audio will be routed exclusively to **BlackHole**, and you won't hear anything.

## If an application still doesn't capture audio

Some recording or streaming applications require you to manually select BlackHole 2ch as the input device.

If no audio is detected:

* Verify your Mac's Output Device is set to **BlackHole** (or your Multi-Output Device).
* Ensure the recording application's input is set to `BlackHole 2ch`.
* Restart the application if it was already open before changing audio devices.

## Need to hear audio again?

When you're finished recording, simply return to:

**System Settings** > **Sound** > **Output**

and switch the Output Device back to your preferred headphones, speakers, or audio interface.

# Need to record both your microphone and system audio?

If you're trying to record:

* Audio from your selected microphone
* Your system audio routed through **BlackHole**

and your recording application only allows you to select a single input device, you'll need to create an `Aggregate Device` that combines both audio sources.

[Click here to learn how to create and use an Aggregate Device.](https://github.com/ExistentialAudio/BlackHole/wiki/Aggregate-Device-(In-Depth))