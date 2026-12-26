# modern_loading

Minimalist dark loading screen for FiveM with a bundled 1080p cinematic background video and upgraded audio player.

- Real FiveM load progress (`loadProgress`, `startDataFileEntries`, `onDataFileEntry`, `performMapLoadFunction`, `onLogLine`)
- Looping 1080p H.264 background video (`html/assets/background.mp4`) with smooth fade-in
- Built-in audio player with 2016 hits playlist, cover art, seek bar, elapsed/total time, loop toggle, mute, volume slider + `%`, and keyboard shortcuts (`Space`, `M`, `ArrowLeft`/`ArrowRight`, `ArrowUp`/`ArrowDown`)
- Rotating server tips & clickable links (`Discord`, website)
- Standalone browser preview (`html/demo.html`)

## Installation

1. Copy the `modern_loading` folder into your server's `resources` directory.
2. Add it to your `server.cfg`:
   ```cfg
   ensure modern_loading
   ```
3. *(Optional)* Place your logo at `html/logo.png`.

## Configuration

Edit `html/config.js`.

### Change server name (`Your server`)

```js
serverName: 'Your server',
serverTagline: 'Roleplay Server',
logoPath: 'logo.png',
```

### Replace background video or switch to images

```js
background: {
    mode: 'video', // 'video' | 'images' | 'solid'
    video: 'assets/background.mp4',
    slideIntervalMs: 8000,
    images: [],
    overlayOpacity: 0.52,
},
```

### Replace or add music tracks

```js
music: {
    enabled: true,
    autoplay: true,
    loopSingle: true,
    defaultVolume: 0.28,
    tracks: [
        { title: 'Cinematic Theme', artist: 'Your server', src: 'assets/music1.m4a' },
    ],
},
```

## Browser Demo

Open `html/demo.html` directly in any web browser to preview the 1080p background video, audio player, tips rotation, and simulated loading progress.
