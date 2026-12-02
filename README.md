# HANN CAMERA MAX PRO — v1.1.0

Android-native CameraX starter with Liquid Glass-inspired UI.

## Implemented in this source
- CameraX live preview
- Rear/front camera switching
- Photo capture to `Pictures/HANN CAMERA MAX`
- FHD-target video recording (actual quality depends on camera support)
- Pinch-to-zoom
- Animated zoom slider / smooth zoom transitions
- Exposure compensation slider (only device-supported range)
- Torch toggle when flash hardware is available
- Runtime inspection of RAW capability advertised by the camera
- Liquid Glass-inspired translucent control panels
- GitHub Actions cloud APK build

## Honest feature status
- RAW: this build checks whether the camera advertises RAW capability; it does not yet save DNG files.
- LOG: not implemented. A true log recording pipeline requires a compatible camera output format / 10-bit or vendor-supported processing path. A flat-looking filter is not genuine sensor LOG.
- LUT: the LUT button is a placeholder. Actual .cube LUT import and GPU application are planned; this build does not claim to apply LUTs.
- Smooth zoom: implemented using animated CameraX zoom-ratio updates and pinch gestures. Smoothness and zoom range depend on device camera hardware.
- HDR: no custom multi-frame HDR engine in this build; uses standard CameraX/JPEG camera processing.

## Build
Requires JDK 17 and Android SDK 36. With Gradle 8.13:
`gradle assembleDebug`

GitHub Actions builds the debug APK on push to main or via Actions > Build HANN CAMERA MAX PRO APK > Run workflow.

## Important
This source has not been compiled or tested on the user's realme C53. Check build logs and test on-device before relying on it. CameraX and Camera2 only expose capabilities supported by the device/vendor.
