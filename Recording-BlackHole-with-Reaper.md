If you're using BlackHole to route your Mac's system audio into REAPER, this guide will show you how to set everything up. By the end, you'll be able to record system audio, play it back through your speakers, and optionally record your microphone at the same time using an Aggregate Device.

## 1. Create an Aggregate Device

Open `Audio MIDI Setup`.

![Audio MIDI Setup](https://github.com/user-attachments/assets/6fc82b58-c80d-451d-b0da-2d476f99cd95)

Click the `+` button and select `Create Aggregate Device`.

![Aggregate Device](https://github.com/user-attachments/assets/58081fdf-3f1f-4681-b142-843207337950)

_Note: You can add BlackHole 2ch and your speakers to the Aggregate Device. If you'd also like to record your microphone, add it as well. Your setup should look similar to the screenshot below._

![Aggregate Device Setup](https://github.com/user-attachments/assets/93f64cb1-7814-44ed-90e9-728f5b71b39a)

Enable `Drift Correction` for all devices except the Clock Source device.

_To learn more about Aggregate Devices, you may click [here](https://github.com/ExistentialAudio/BlackHole/wiki/Aggregate-Device-(In-Depth))._

## 2. Configure REAPER

Open `REAPER`, then go to `Settings`.

![Settings](https://github.com/user-attachments/assets/82cb1cd1-f3b2-4922-b473-0b21e287e0f2)

Navigate to `Audio` > `Device`, then set your Audio Device to the Aggregate Device you just created.

![Audio Device](https://github.com/user-attachments/assets/5b70219d-b496-4931-baa1-847b4d996b6b)

## 3. Create a Recording Track

Click the `+` button to create a new track.

![Add Track](https://github.com/user-attachments/assets/c8e63f5d-b08e-4e05-9a67-5ca98582c092)

Click the track's Input selector, then choose:

Input: Stereo > `Input 1 (BlackHole 2ch) / Input 2 (BlackHole 2ch)`

![Input Selector](https://github.com/user-attachments/assets/fdbbd9ea-951d-4b63-b2f4-e2210ba0d3c7)

## 4. Prepare the Track for Recording

Click the `Record Arm` button (red circle) on the track.

![Record Arm](https://github.com/user-attachments/assets/5b9ef848-1602-4383-a23c-85757fcec793)

Next to the Record Arm button, click `Record Monitoring` and set it to `Off`.

_**Important**: Disabling Record Monitoring prevents an audio feedback loop while recording._

![Record Monitoring Off](https://github.com/user-attachments/assets/f529479b-a253-4315-980c-78b6f94acc3c)

## 5. Configure the Playback Output

In the Mixer, click the diagonal stripes icon to configure the `Audio Hardware Output`.

![Audio Hardware Output](https://github.com/user-attachments/assets/caf627d7-20a6-4d17-bfb7-dbd20e64e6ef)

Under Audio Hardware Outputs, select the speakers that you added to your Aggregate Device.

![Audio Hardware Output 2](https://github.com/user-attachments/assets/8f2ff8ff-30ba-43dd-a2ee-bcf19042fe39)

![Audio Hardware Output 3](https://github.com/user-attachments/assets/58650345-474a-4b48-ab1b-c0a5664d31da)

This allows REAPER to play back your recordings through your speakers while continuing to record audio from BlackHole.

## 6. Start Recording

Click the `Record` button on the transport bar above the mixer, or press `⌘ + R.`

REAPER will begin recording the system audio being sent to BlackHole 2ch.

![Start Recording](https://github.com/user-attachments/assets/b6f5149f-6673-4851-9122-629201f57124)

_**Optional**: If you added your microphone to the Aggregate Device, create another track and select Input: Mono, then choose your microphone as the input._

## Help us improve our tutorials

Was anything in this guide unclear, or is there another BlackHole setup you’d like us to cover? [Share your feedback or request a tutorial](https://forms.gle/uMg4Ld6dEY3zMu778).

Your suggestions help us improve our guides and plan future tutorials.