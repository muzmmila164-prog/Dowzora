# DOWZORA — Flutter starter source

This is the first runnable starter project for Android and Windows.

## What works in this starter
- DOWZORA branded interface
- Paste a URL and detect YouTube, TikTok, Facebook, Instagram, or X
- Download a direct HTTP/HTTPS media-file URL ending in `.mp4`, `.mov`, `.m4v`, `.webm`, or `.mp3`
- Show download progress and save to the device's app-specific external folder on Android or Downloads folder on Windows (when supported)

## Important limitation
This is **not yet** a universal downloader for social-platform page URLs. A page link from YouTube/TikTok/Facebook/Instagram/X is not the same as a direct media-file URL. Platform integrations must use official/authorized APIs and comply with each platform's terms, copyright rules, and download permissions. Do not bypass DRM, access controls, or platform restrictions.

## Build requirements
Install Flutter SDK and Android Studio for Android builds. For Windows builds, use Windows 10/11 with Visual Studio Desktop development with C++ workload.

From this folder:
```bash
flutter create . --platforms=android,windows
flutter pub get
flutter run -d android
```

To build Android APK:
```bash
flutter build apk --release
```

To build Windows:
```bash
flutter build windows --release
```

The generated APK/EXE must be built on a configured Flutter build machine. This source ZIP does not contain compiled APK or EXE files.
