# HI! As of Sep. 10 2019, you may notice some things are different or broken!! Please be patient as things are adjusted to work with the new SteamVR version (1.7.15) 
### Please read the suggestions posted at the top section [here](https://github.com/pushrax/OpenVR-SpaceCalibrator/wiki/Troubleshooting-and-FAQ) for some temporary workarounds!



***

It's recommended to use the VIVE Trackers 2018 since they have less interference with the Oculus Touch controllers.

I recommend you to join this Discord server if you have any questions: <https://discord.gg/bkRgTVw>.
You can also check [this document](https://github.com/pushrax/OpenVR-SpaceCalibrator/wiki/Troubleshooting-and-FAQ) for fixes to common issues.

If you found any issues with this guide, please contact us on Discord or create and an issue within this repository.

**NOTE:** If your trackers are not showing up in the SteamVR desktop window, follow the configuration editing steps which can be found [[here|Troubleshooting-and-FAQ#manual-config-modification]]. You **must** close SteamVR before doing any of the listed methods.

_Written by Ind3x. Thanks to Dj Lukis.LT, Kaori and tach for several additional hints._

0. Set up your basestations as per the guide [[here|Troubleshooting and FAQ#basestation-setup]] (TL;DR opposite corners with line of sight to eachother, and on channels `b` and `c`)
1. Connect the Oculus Rift and the Oculus Sensors to your PC. Turn on the VIVE Base Stations.
2. Install __SteamVR__, start it and finish the tutorial if necessary
3. Close SteamVR
4. Download and install __[OpenVR SpaceCalibrator](https://github.com/pushrax/OpenVR-SpaceCalibrator/releases/latest)__
5. (Optional, if you need Playspace Mover) Download and install __[OpenVR AdvancedSettings](https://github.com/OpenVR-Advanced-Settings/OpenVR-AdvancedSettings/releases/latest)__ 
    * To set up the bindings for space drag, follow the quick start guide [here](https://i.imgur.com/XRPgtgP.jpg)
6. Open SteamVR.
7. Pair your Trackers. Do that one by one: Connect the first dongle, pair it with a tracker. Connect the second one, pair it. Connect the third one, pair it. __[[In depth pairing instructions.|Troubleshooting and FAQ#pairing-instructions-and-initial-setup]]__
8. Turn off the Trackers and put on your Oculus Rift.
9. Open `SPACE CAL` within the SteamVR overlay and click `Copy Chaperone Bounds to profile`
10. Turn on the first Tracker (don't worry, it will show up in a completely different place than you would expect)
11. Open `SPACE CAL` within the SteamVR overlay and select one Oculus Touch controller and one Vive Tracker
12. Start the calibration while holding both selected devices in one hand and move it around like an 8 ([example](https://cdn.discordapp.com/attachments/453627478594945034/530198102200549395/tracking-calibration.gif))
13. The Vive Tracker should snap into the correct place when the calibration is finished and the calibration will be automatically saved. You only have to do it for one tracker. The calibration will be applied to the other ones automatically.
14. Turn on your other Trackers
15. Open VRChat and have fun
16. When SteamVR complains about an uncalibrated play area: Go back to the main menu, then game library and then VRChat a second time
17. (Do this only when everything above works) Update your Trackers and the Base Stations:
    1. [Instructions by HTC for the Trackers](https://www.vive.com/eu/support/wireless-tracker/category_howto/updating-the-firmware.html)
    2. [Instructions by HTC for the Base Stations](https://vive.com/eu/support/vive/category_howto/updating-the-base-stations-via-cable-connection.html)

_Updated: 05.03.2019_