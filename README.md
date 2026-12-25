# Music Player

A browser-based music player built with HTML, CSS and JavaScript. Pick a song from the “Trending Now!” list and control playback from the bottom bar.

Developed as an internship project during Bachelor of Engineering in Computer Science and Engineering (VTU, 2023–24).

## Features

- Song list with cover art and track duration
- Play and pause from the bottom bar, or start any song from the list
- Next and previous track controls
- Seek bar to move within a song
- Current song name with an animated “now playing” indicator

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript (HTML5 Audio API)
- Font Awesome icons

## Project Structure

```
├── index.html     # Page layout and song list
├── style.css      # Styling
├── script.js      # Playback logic
├── covers/        # Cover images (1.jpeg to 10.jpeg)
└── songs/         # Audio files (1.mp3 to 10.mp3)
```

## Getting Started

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   ```
2. Add your own audio files to the `songs/` folder, named `1.mp3` to `10.mp3`. Audio files are not included in this repository.
3. Open `index.html` in a modern browser. An internet connection is needed to load the icons.

To change the titles, edit the `songs` array in `script.js`. Track durations are written in `index.html`.

## Known Limitations

- The next song does not start automatically when one ends.
- The play icons in the song list can get out of sync with the bottom controls.

## Future Improvements

- Autoplay, shuffle and repeat
- Volume control and elapsed time display
- Search and playlists
