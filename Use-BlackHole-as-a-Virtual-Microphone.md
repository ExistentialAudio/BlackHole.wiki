BlackHole can be used as a virtual audio input for applications that accept microphone or audio input devices. This allows you to send audio from your Mac to applications such as Discord, Zoom, OBS, and other audio software.

# Before You Begin

Make sure BlackHole is installed on your Mac.

For this guide, we'll use BlackHole 2ch as the example.

## 1. Create a Multi-Output Device

Click [here](https://github.com/ExistentialAudio/BlackHole/wiki/Getting-Started:-Creating-a-Multi-Output-Device) for the complete guide on how to create a Multi-Output Device.

After setting it up, your Multi-Output Device now sends audio to both BlackHole and your physical playback device.

## 2. Select the Multi-Output Device as Your Audio Output

Set the Multi-Output Device as the output device for the audio you want to route.

For example, you can select it as the output device in your DAW or set it as your Mac's system output.

Audio will now be sent to both destinations:

```mermaid
flowchart LR
    A[Audio Source] --> B[Multi-Output Device]
    B --> C[BlackHole 2ch]
    B --> D[Speakers / Headphones]
```

This allows the receiving application to access the audio through BlackHole while you continue listening normally.

## 3. Select BlackHole in the Receiving Application

Open the application where you want to receive the audio.

Look for its Microphone, Input Device, or Audio Input settings and select:

**BlackHole 2ch**

For example, in OBS, you can add an Audio Input Capture source and select BlackHole 2ch.

![Select New Input](https://github.com/user-attachments/assets/17db34b6-868d-4a36-827b-7cfd04e3a2a7)

The application will now receive the audio being sent through BlackHole.

### Example: Sending DAW Audio to Another Application

Suppose you want to send audio from Logic Pro to Discord while still hearing Logic through your headphones.

Your setup would be:

```mermaid
flowchart LR
    A[Logic Pro] --> B[Multi-Output Device]
    B --> C[BlackHole 2ch]
    B --> D[Headphones]
    C --> E[Discord]
```

Logic Pro sends its output to the Multi-Output Device. The Multi-Output Device duplicates that output to both BlackHole and your headphones.

Discord then uses BlackHole as its input and receives the audio from Logic.

### Sending System Audio

The same setup can be used to route your Mac's system audio.

Set the Multi-Output Device as your Mac's sound output. Your system audio will then be sent to both your normal playback device and BlackHole.

You can select BlackHole as the input device in the application receiving the audio.

This can be useful for sending:

* Music or streaming audio
* Web browser audio
* Videos
* System sounds
* Audio from other applications

### Sending Your Microphone Along With the Audio

A Multi-Output Device only handles outputs. It does not combine your physical microphone with BlackHole.

If you need to send both your microphone and BlackHole audio to the same application, you can create an Aggregate Device containing your microphone and BlackHole.

> Note: This is not necessary when your microphone is already being recorded through your DAW. In that case, the DAW can send both the microphone and other audio through the Multi-Output Device and into BlackHole.

For example:

```mermaid
flowchart TD
    A[Microphone] --> C[Aggregate Device]
    B[BlackHole] --> C
    C --> D[Receiving Application]
```

See [Aggregate Device (In Depth)](https://github.com/ExistentialAudio/BlackHole/wiki/Aggregate-Device-(In-Depth)) for more information.

## Troubleshooting

### I can hear the audio, but the receiving application can't

Make sure:

* Your Multi-Output Device contains BlackHole 2ch.
* The source application is using the Multi-Output Device as its output.
* The receiving application is using BlackHole 2ch as its input.
* Audio is playing through the source application.

### I can't hear anything after selecting the Multi-Output Device

Check that your speakers or headphones are included in the Multi-Output Device alongside BlackHole.

BlackHole does not provide physical audio playback by itself. The purpose of the Multi-Output Device is to send the audio to both BlackHole and your chosen playback device.

### BlackHole doesn't appear in the receiving application

Make sure BlackHole is installed correctly and restart the receiving application.

You can also verify that BlackHole appears in Audio MIDI Setup.

### The audio is delayed or out of sync

When using multiple audio devices, differences in their clocks can cause synchronization issues. Check your Multi-Output Device configuration and make sure the appropriate device is selected as the primary device.