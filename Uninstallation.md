## Uninstallation Instructions

### Using Terminal

1. Open Terminal
2. Close all audio applications
3. Run `sudo rm -R /Library/Audio/Plug-Ins/HAL/BlackHole.driver`
4. Run `sudo killall coreaudiod`

**Catalina: Restart computer**

### Manually

1. Delete `BlackHole.driver` from `Library/Audio/Plug-Ins/HAL/`
2. Restart computer