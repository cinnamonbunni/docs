# Custom ROM installation guide
>[!IMPORTANT]
> - An unlocked bootloader (https://wiki.lineageos.org/devices/guam/install/variant1/#unlocking-the-bootloader)
> - Reading comprehesion
> - A microUSB cable
> - A computer/a phone with a OTG adapter and something like Bugjaeger

## Clean Flash instructions
- Flash these partitions with fastboot flash, commonly, they´re found in the ROM´s download:
  - dtbo
  - recovery
  - boot
- Reboot to recovery with
  - fastboot reboot recovery
- Perform a Factory Reset (if first time flashing)
- Sideload the package with this command:
  - adb sideload rom-filename.zip
- When prompted, reboot to recovery.
- If you want to install any addons, like GAPPS (don´t flash them if the ROM already includes it.), sideload them.
- Reboot to system.
