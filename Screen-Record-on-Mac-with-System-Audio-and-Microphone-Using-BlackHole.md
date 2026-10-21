By default, macOS screen recording can capture your microphone, but capturing your Mac's system audio at the same time requires additional audio routing. With **BlackHole**, you can route system audio into your recording alongside your microphone.

This setup is useful for _creating tutorials_, _software demonstrations_, _presentations_, _online courses_, _gameplay recordings_, and other screen recordings where you need to capture both the audio from your Mac and your own voice.

In this guide, we'll use **BlackHole**, a **Multi-Output Device**, and an **Aggregate Device** to combine your system audio and microphone into a single input that can be used by macOS's built-in screen recording tool.

# Create a Multi-Output Device

To begin, we'll create a **Multi-Output Device**. This allows your Mac to send system audio to both your normal audio output and BlackHole at the same time. Click [here](https://github.com/ExistentialAudio/BlackHole/wiki/Getting-Started:-Creating-a-Multi-Output-Device) for the full guide on how to set it up.

# Monitoring your Headphones

It is highly recommended to monitor your audio using headphones when using this setup.

Since your Mac's system audio is being routed through **BlackHole** while your microphone is also being captured, using external speakers can cause the microphone to pick up the audio coming from those speakers. This can create a feedback loop, resulting in echo, unwanted noise, or even a loud feedback sound.

For the best results:

* Use headphones or earphones instead of speakers.
* Make sure your microphone is positioned appropriately to avoid picking up headphone leakage.
* Keep your headphone volume at a comfortable level to minimize the chance of microphone bleed.

Using headphones ensures that your system audio stays in the recording without being picked up again by your microphone.

# Set your Multi-Output Device as your Mac's Sound Output

Now we'll set the Multi-Output Device as your Mac's audio output.

* Open `System Settings`.
* Select `Sound`.
* Under `Output`, select the **Multi-Output Device** you created.

![Output](https://github.com/user-attachments/assets/67516978-3bdc-4faf-880a-2f02c6325bac)

Play some audio from your Mac to make sure everything is working. You should hear the audio through your headphones or speakers as normal.

At the same time, the system audio is now being sent to **BlackHole**.

# Create an Aggregate Device

Next, we'll combine your microphone and **BlackHole** into a single input device. The Aggregate Device combines the audio from your microphone and BlackHole so that both can be captured by the screen recording. Click [here](https://github.com/ExistentialAudio/BlackHole/wiki/Aggregate-Device-(In-Depth)) for the full guide on how to set it up.

# Start a Screen Recording

Now that your audio devices are configured, you can start recording your screen.

* Press `Shift + Command + 5` to open the macOS Screenshot toolbar.
* Select R`ecord Entire Screen` or `Record Selected Portion`.
* Click `Options`.
* Under `Microphone`, select the **Aggregate Device** you created.
* Start the recording.

Your screen recording will now receive audio from both your microphone and BlackHole.

## Testing the recording

Before recording an important video, it's a good idea to test both audio sources.

* Play some audio from your Mac.
* Speak into your microphone.
* Start a screen recording.
* Stop the recording after a few seconds.
* Play the recording back.

You should hear both your system audio and microphone audio in the recording.

If you can hear your microphone but not the system audio, check that BlackHole is selected in both the Multi-Output Device and Aggregate Device.

## Troubleshooting

### I can't hear my system audio

Make sure your Multi-Output Device is selected as your Mac's output device.

Also check that both your normal speakers or headphones and BlackHole 2ch are selected within the Multi-Output Device.

### The recording only contains my microphone

Make sure BlackHole 2ch is included in your Aggregate Device.

Also verify that your Aggregate Device is selected under Microphone in the Screenshot toolbar's Options menu.

### The recording only contains system audio

Make sure your microphone is included in the Aggregate Device and that it is working correctly in macOS.

You can check your microphone under System Settings → Sound → Input.

### The audio is out of sync

Open Audio MIDI Setup and make sure Drift Correction is enabled for BlackHole in both the Multi-Output Device and Aggregate Device.

### I don't see BlackHole in Audio MIDI Setup

Make sure BlackHole has been installed correctly. After installation, reopen Audio MIDI Setup and check the available audio devices.

## Help us improve our tutorials

Was anything in this guide unclear, or is there another BlackHole setup you’d like us to cover? [Share your feedback or request a tutorial](https://forms.gle/uMg4Ld6dEY3zMu778).

Your suggestions help us improve our guides and plan future tutorials.