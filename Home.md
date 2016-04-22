# Welcome to the SteamVR-OSVR controller driver wiki! 

## Attention! This driver is now replaced by a Sixense SDK based implementation provided by Valve. For more information visit https://github.com/betavr/steamvr_driver_hydra/wiki.

## Changelog

- v0.01 (16.04.16)
  - Added support for the Razer Hydra
  - Download: https://mega.nz/#!8kw22Qhb!DQO0lIPQ2A_1BH3iGkgUSxXB5jK-eqAmof5QVOh9REk
- v0.02 (16.04.17)
  - Modified trigger behaviour to mimic the Vive's dual action trigger
  - Remapped Button 1 to Touchpad button on the Vive
  - Download: https://mega.nz/#!U041kT6a!QYd9PVUImFoClveUBRjZiq-P1QBAdTp0XAxTu7Mc-ns
- v0.021 (16.04.17)
  - Fixed missing comma causing json parse error in the included steamvr.vrsettings file.
  - Download: https://mega.nz/#!xt4mAASI!R3ecDmr_YP_pAeOdqbhtAhmgidifzqNOtl3tvH7y96E
- v0.022 (16.04.18)
  - Added some velocity and acceleration data to the pose. It is now possible to play fetch with the robot doggie. :+1: 
  - Download: https://mega.nz/#!04BWRBrK!J0Z14bxR0nyhgZyHDASc0prTa2VJHKtfzMhIiNYoY3o


## Installation

1. Download and install the OSVR-Core runtime: http://access.osvr.com/binary/osvr-runtime-installer
No additional configuration is needed, since the hydra driver is part of the core package. Before starting steamvr, you are going 
to have to start the OSVR server manually from the start menu.

2. Copy the "driver_osvr" directory to "c:\Program Files (x86)\Steam\steamapps\common\SteamVR\drivers\"

3. Copy "steamvr.vrsettings" to "c:\Program Files (x86)\Steam\config\", overwrite preferably, or 
copy the [osvr] section to your own config, and also make sure to copy the activateMultipleDrivers setting under [steamvr] section.

4. Calibration: in this very early release calibration is done by editing the values in steamvr.vrsettings. 
In-game calibration isn't yet supported, but will be soon... until then, try to place the hydra base station 
near where it appears in VR, and then finetune that position by altering these values in the settings:

 - leftHandVecWorldFromDriverTranslationX, rightHandVecWorldFromDriverTranslationX: offset position to left/right
 - leftHandVecWorldFromDriverTranslationY, rightHandVecWorldFromDriverTranslationY: offset position to up/down
 - leftHandVecWorldFromDriverTranslationZ, rightHandVecWorldFromDriverTranslationZ: offset position to front/rear

5. Device id: this shouldn't be changed, unless something unexpected happens - like loading additional steamvr drivers. 
For rift+hydra leave this at default.

## Known problems:

- The right joystick button doesn't work due to an OSVR-Core bug: https://github.com/OSVR/OSVR-Core/issues/344

- The tracking camera of the Rift will only be detected when it first reports motion. If the HMD is not visible to the camera 
when SteamVR is loading the hydra driver, then a different device id will be used than what is set in the config, which will 
result in an unusable left controller. To fix this, simply restart steamvr while moving the hmd to a place where the camera can see it.


## Button mapping

- (Hydra) 		-> (Vive)
- Button 1		-> Touchpad button
- Button 2		-> Dashboard back button
- Button 3		-> Application menu button
- Button 4		-> Button A (?)
- Middle button 	-> System button
- Joystick button	-> Touchpad button (same as button 1)
- Bumper			-> Grip button
- Joystick 		-> Touchpad
- Trigger			-> Trigger

## Troubleshooting

- First always check the Steamvr log: c:\Program Files (x86)\Steam\logs\vrserver.txt. If you don't see driver_osvr labelled lines, then the driver isn't being loaded at all. When the driver is properly installed, you should see these line in the log:

     > driver_osvr: ServerDriver_OSVR::Init() called.  
     > Sun Apr 17 2016 08:19:18.578 - driver_osvr: Razer Hydra support enabled  
     > Sun Apr 17 2016 08:19:18.641 - driver_osvr: ServerDriver_OSVR::GetTrackedDeviceCount(): Detected 2 tracked devices.  