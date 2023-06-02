### 1. Download Xcode

Search for `Xcode` in the macOS App Store
Click `Get`

### 2. Clone BlackHole

Open Xcode

In the menu bar on the top click on `Source Control` -> `Clone`

Paste `https://github.com/ExistentialAudio/BlackHole.git` in the search bar

Click `Clone` and choose a download location.


### 3. Build BlackHole

NOTE: If you are having issues with signing unselect `Automatically manage signing` and make sure `Team` is set to `none`. 

In the `BlackHole` folder open `BlackHole.xcodeproj` with Xcode

Near the top left click the play icon to build.

### 4. Install

From the menu select `Product`->`Show Build Folder in Finder`

Copy `BlackHole.driver` and paste in `Library/Audio/Plug-Ins/HAL/`

Restart CoreAudio with Terminal command `sudo launchctl kickstart -kp system/com.apple.audio.coreaudiod`