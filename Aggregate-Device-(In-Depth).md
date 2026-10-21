# What is an Aggregate Device?

An `Aggregate Device` is a virtual audio device in macOS that combines two or more audio devices into a single input. This allows applications that can normally select only one audio device to access multiple devices simultaneously.

# Common Uses for Aggregate Devices

Aggregate Devices are useful in several scenarios, including:

* Recording your microphone and system audio at the same time.
* Combining multiple microphones into a single recording source.
* Using several audio interfaces simultaneously.
* Capturing audio from virtual devices such as BlackHole alongside physical audio hardware.
* Streaming or podcasting setups that require multiple audio sources to be available within a single application.
* DAWs or recording software that only allow one audio input device to be selected at a time.

# Example Setup: Recording Your Microphone and System Audio into Audacity

In this example, we will record both:

* Your MacBook's built-in microphone
* Your system audio routed through BlackHole

These sources will be combined into a single Aggregate Device and recorded in Audacity.

# Easy Step-by-Step Instructions for Recording with an Aggregate Device

## 1: Open Audio MIDI Setup.

Launch `Audio MIDI Setup` from `Applications`.

![Audio MIDI Setup](https://github.com/user-attachments/assets/46c2daba-3790-4222-a675-b8bef12f0a7a)

## 2: Create an `Aggregate Device`

Click the `+` button in the lower-left corner and select `Create Aggregate Device`.

![Aggregate Device](https://github.com/user-attachments/assets/7dae6fde-1de1-4ab5-8daf-757057aa288f)

## 3: Add Your Devices

Select the audio devices you want to combine:

* MacBook Microphone (Channel 1)
* BlackHole (Channels 2 and 3)

Enable `_Drift Correction_` for `BlackHole` to help maintain synchronization between devices.

![Customize Aggregate Device](https://github.com/user-attachments/assets/c261fe04-69f4-43f2-bd80-f7aee3627eb3)

## 4: Configure Audacity

Open `Audacity` (or any DAW/recording app of your preference), and customize your audio setup. For this app, we will open `Preferences`.

![Configure Audacity](https://github.com/user-attachments/assets/31aa466d-f74c-4699-8b53-5add1dbdaa6a)

## 5: Select the Aggregate Device

Under `Recording Device` (sometimes called `Audio Input Device` in other applications), select the Aggregate Device you just created.

![Configure Audacity](https://github.com/user-attachments/assets/d304b8a6-5fe4-46c8-83e8-d3bfd48c3935)

## 6: Select the Appropriate Recording Channels

Go to:
`Audio Setup` → `Recording Channels`
Choose the number of channels required for your setup.
**Important**: Aggregate Devices do not automatically mix all sources together. Instead, they expose all channels from all included devices.
For example:

* Selecting `Mono` (1 Channel) records only the first channel.
* Selecting `Stereo` (2 Channels) records only the first two channels.

The correct channel count depends on how many channels are provided by each device in your Aggregate Device.

![Recording Channels](https://github.com/user-attachments/assets/35a545d1-d98c-404f-ba2d-6487647cecec)

## 7: Create Tracks and Record

If needed, create additional tracks and assign them to the appropriate input channels.

![Create Track](https://github.com/user-attachments/assets/83050eb1-dbb4-4599-bce9-8efe3b2d5737)

Start recording and verify that both your microphone and system audio are receiving signals.

![Record Track](https://github.com/user-attachments/assets/f958de22-6a2e-41a7-a97e-2596ac9a8e23)

# Potential Downsides of Aggregate Devices

While Aggregate Devices are powerful, they can introduce some challenges:

* `Clock synchronization` issues between devices can cause clicks, pops, or audio drift over time. Click [here](https://github.com/ExistentialAudio/BlackHole/wiki/Adjust-Virtual-Clock) to learn more.
* Devices running at different sample rates may fail to work correctly together.
* Some applications may not properly recognize or map Aggregate Device channels.
* Additional configuration is often required to determine which channels belong to which device.
* Troubleshooting can be more complex than using a single audio interface.
* Latency may increase slightly depending on the devices being combined.
* If one device disconnects or changes settings, the Aggregate Device may stop functioning correctly until reconfigured.

For best results, ensure all devices are configured to use the same sample rate (for example, 48 kHz), and enable Drift Correction on secondary devices when appropriate.

## Help us improve our tutorials

Was anything in this guide unclear, or is there another BlackHole setup you’d like us to cover? [Share your feedback or request a tutorial](https://forms.gle/uMg4Ld6dEY3zMu778).

Your suggestions help us improve our guides and plan future tutorials.