# This guide on routing audio from a DAW to OBS using BlackHole is useful in a lot of real-world situations. Here are some examples:

* **Streaming live music performances**: Play instruments or sing through your DAW while using plugins like EQ, compression, reverb, or Auto-Tune, then stream the processed audio to OBS.
* **DJ livestreams**: Route audio from DJ software (such as Rekordbox, Serato, or Mixxx) through your DAW to add mastering effects, limiters, or audio processing before sending it to OBS.
* **Podcasting**: Use your DAW to improve microphone quality with noise reduction, compression, and EQ before broadcasting on YouTube, Twitch, TikTok Live, or Facebook Live.
* **Online music lessons**: Teach piano, guitar, production, or vocals while letting students hear both your microphone and your DAW audio with high-quality processing.
* **Gaming with processed microphone audio**: Improve your microphone sound using your DAW instead of relying on OBS filters, while also allowing you to trigger sound effects or music.
* **Recording tutorials and screen captures**: Create software tutorials where viewers hear your voice and the DAW's audio at the same time.
* and a lot more!

# 1. Multi-Output Device Configuration

## 1.1: Open Audio MIDI Setup

Press `Command`+ `Space` in your Mac to open `Spotlight Search` and look for `Audio Midi Setup`, then open it.

<img width="712" height="542" alt="image11" src="https://github.com/user-attachments/assets/4f65332b-5318-4fe7-88ab-1b6dbdb28159" />

## 1.2: Create a Multi-Output Device

In the bottom-left corner of the _Audio MIDI Setup_ window, click the “`+`” (Add) button , then select `Create Multi-Output Device` from the menu.

<img width="554" height="360" alt="image6" src="https://github.com/user-attachments/assets/eb32bfea-4c22-4214-85a1-d90dea5ddab1" />

## 1.3: Configure the Multi-Output Device

In the list of audio devices, check the boxes for:

* Your preferred output device (e.g., headphones or speakers)
* `BlackHole`

_Note, please enable `Drift Correction` for `BlackHole` to help keep audio playback synchronized across devices._

<img width="912" height="592" alt="image10" src="https://github.com/user-attachments/assets/a73ff198-3607-4394-896e-bbec7c27d74d" />

## 1.4: Set Multi-Output Device as System Output

* Open `System Settings` (or `System Preferences`, depending on your macOS version).
* Go to `Sound`.
* Under `Output`, select Multi-Output Device as your system audio output

<img width="827" height="921" alt="image3" src="https://github.com/user-attachments/assets/d124a4e8-0397-43f5-bc98-3853523d6b9c" />

# 2. DAW and OBS setup

## 2.1: Open Your DAW Settings

Launch your chosen DAW (e.g., Ableton Live), and open the `Settings`/ `Preferences` menu.

<img width="1999" height="382" alt="image8" src="https://github.com/user-attachments/assets/5c0e07e0-03d6-4b2d-b980-22b16eef42c8" />

## 2.2: Select the Multi-Output Device

Locate the `Audio Output Device` setting, and set the output device to `Multi-Output Device`.

<img width="596" height="608" alt="image9" src="https://github.com/user-attachments/assets/87788ef7-f687-47e1-b20f-c9aae3978fe5" />

## 2.3: Test Audio Playback

Load an audio file or project in your DAW, then press play to confirm that audio is playing correctly. At this stage, you should **still** be able to hear audio through your selected speakers or headphones.

## 2.4: Add BlackHole in OBS

Open `OBS Studio`, and in the `Sources` panel, click the “`+`” (Add) button, then select “`Audio Input Capture`”.

## 2.5: Create a New Audio Input Source

Name your new Audio Input Device and click ‘OK’ to continue.

<img width="351" height="310" alt="image5" src="https://github.com/user-attachments/assets/d9bd6d9d-f0e8-4788-bb65-d00c5dbcea4e" />

## 2.6: Select BlackHole as Input

In the device list, choose `BlackHole 2ch` as the audio input source, and click ‘`OK`’ to continue.

<img width="832" height="724" alt="image4" src="https://github.com/user-attachments/assets/17db34b6-868d-4a36-827b-7cfd04e3a2a7" />

## 2.7: Confirm Audio is Reaching OBS

While the audio in your DAW is playing, you should see the audio meter moving for your newly added BlackHole input.

<img width="1999" height="534" alt="image12" src="https://github.com/user-attachments/assets/ceb95420-a911-4b14-9f75-6f722b7f93f9" />

## 2.8: Add Your Microphone

In the `Sources` panel, click “`+`” (Add) again, select `Audio Input Capture`, and name the source accordingly (e.g., _Microphone_) then click `OK`. Select your preferred microphone device and confirm.

<img width="832" height="724" alt="image7" src="https://github.com/user-attachments/assets/d68e8e43-b784-4362-b680-1546abcfb651" />

## 2.9: Verify Audio Setup

Keep playing audio from your DAW, and speak into your microphone at the same time. In the `OBS Audio Mixer`, you should see:

* Audio levels moving for your DAW (BlackHole)
* Audio levels moving for your microphone

<img width="257" height="215" alt="image2" src="https://github.com/user-attachments/assets/e55f5090-2f91-4833-8037-4f509b77a0ce" />

This confirms that both your system audio and microphone are working correctly in OBS. Congratulations!