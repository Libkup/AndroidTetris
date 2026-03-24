# Android Tetris

A classic Tetris game built with HTML5 + Capacitor for Android.

## Features

- Classic Tetris gameplay
- Ghost piece (shows where block will land)
- Wall kick rotation
- Score, level, and line tracking
- Touch-optimized mobile controls
- Next piece preview

## Build

```bash
npm install
npm run build
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```

APK will be at: `android/app/build/outputs/apk/debug/app-debug.apk`

## Controls

- **Left/Right**: Move piece
- **Up / Rotate**: Rotate piece
- **Down**: Soft drop
- **Hard Drop**: Instant drop
- **Pause**: Pause/resume game
