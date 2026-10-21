Audacity is a free, open-source audio editor that's popular among beginners and professionals alike. It's lightweight, easy to use, and a great choice if you want to record, edit, or learn the basics of audio production without purchasing expensive software.

In this guide, you'll learn how to record audio from BlackHole into Audacity. Whether you're capturing system audio, recording a livestream, or saving audio from another application that's already routed through BlackHole, this setup lets you record the audio directly into Audacity for editing or exporting.

# Before You Begin

This guide assumes that **BlackHole has already been configured as the destination for the audio you want to record.** If you haven't routed your system audio or application audio to BlackHole yet, complete that setup first before continuing.

Also, if you want to hear the audio on your headphones/speaker while recording it, you may [click here to learn how to setup a Multi Output Device](https://github.com/ExistentialAudio/BlackHole/wiki/Getting-Started:-Creating-a-Multi-Output-Device).

## 1. Open Audio Settings

Configure settings by clicking: `Audio Setup` > `Audio Settings`

![Audio Settings](https://github.com/user-attachments/assets/50bd8a9b-3b87-4f75-aed1-ae688c0c4826)

## 2. Select BlackHole as the Recording Device

Set Recording Device to `BlackHole` and Channels to `2 (Stereo)`.

![Recording Device](https://github.com/user-attachments/assets/2d065585-efcb-4aa3-8c60-c03324910df7)

## 3. Start Recording

Given that you’ve already configured the audio you want to send to BlackHole, you may start recording from that audio source. It should appear like this:

![Start Recording](https://github.com/user-attachments/assets/7396cda9-6025-4585-b217-de8c4656c5d3)

## Troubleshooting

### No sound is coming through BlackHole into Audacity.

Check `System Preferences` -> `Security & Privacy` -> `Privacy` -> `Microphone` to make sure your Audacity has microphone access.

![No Sound](https://github.com/user-attachments/assets/0b6c5e8e-8eb9-44fd-9c97-05cb25857cd7)

### If Audacity is not listed. Try the following.

1. Place **Audacity** in the downloads folder.
2. Open **Audacity**
3. Grant access to use the microphone.
4. Restart **Audacity** if necessary.

### The recording device doesn't appear

If BlackHole is not listed as a recording device:

1. Confirm that **BlackHole** is installed correctly.
2. **Restart Audacity** after installing **BlackHole**.
3. If necessary, _restart your Mac_ so the virtual audio device is recognized.

### The recording is silent

If Audacity is recording but the waveform is flat:

1. Verify that the application _(Audio Output)_ or system audio _(System Settings on your Mac > Sound)_ is actually being routed to **BlackHole**.
2. Check that the correct **BlackHole** device (2ch, 16ch, etc.) is selected in **Audacity**.
3. Play audio and confirm that **BlackHole** is receiving a signal before starting the recording.

## Help us improve our tutorials

Was anything in this guide unclear, or is there another BlackHole setup you’d like us to cover? [Share your feedback or request a tutorial](https://forms.gle/uMg4Ld6dEY3zMu778).

Your suggestions help us improve our guides and plan future tutorials.