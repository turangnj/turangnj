# Lyvora

Lyvora is an Android music prototype. It includes discovery and search screens, a library, a persistent mini-player and a full-screen view for playback and lyrics.

## Implementation

The Android interface uses Jetpack Compose. A separate Node.js gateway handles catalog and lyrics integrations, with cache and authentication modules on the server side. Keeping those responsibilities outside the Android UI gives the app one service interface for those integrations.

## Android preview

<p>
  <img src="https://raw.githubusercontent.com/Turan-Fd/lyvora/main/docs/screenshots/home.jpg" alt="Discovery feed and mini-player" width="224">
  <img src="https://raw.githubusercontent.com/Turan-Fd/lyvora/main/docs/screenshots/album.jpg" alt="Album details and track list" width="224">
</p>

**Stack** · Kotlin, Jetpack Compose, Node.js

[Source code and setup](https://github.com/Turan-Fd/lyvora)
