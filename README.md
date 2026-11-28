# New Wallpaper Tryouts — DroidWall Studio

This is a clean source project based on the repository ZIP supplied for review.

## Build

The GitHub Actions workflow is at `.github/workflows/build-apk.yml`. Upload the **contents** of this folder to the root of a new GitHub repository, including the hidden `.github` folder, then open Actions and check the build run.

## Important status and limitations

- The Kotlin wallpaper renderer has been replaced with the revised renderer. It includes native drawing for the Cyber Grid, Cosmic Nebula, Liquid Aurora and Matrix Rain presets, plus touch-event handling and rotation-sensor/home-screen offset input.
- The renderer is not pixel-identical to the HTML preview. The browser preview and Android renderer still use different drawing implementations.
- The HTML editor's custom image/video upload is not yet connected to Android's native wallpaper service. Custom media therefore will not work as a live wallpaper in this project yet.
- Touch and sensor behaviour depends on the launcher/device delivering wallpaper touch events and rotation sensor data.
- This source bundle has not been compiled or device-tested in this environment. A successful GitHub Actions build only confirms compilation; it does not prove every effect works on a phone.

Keep this as a separate test repository. Do not delete your existing working repository or APK until this version has been built and tested.
