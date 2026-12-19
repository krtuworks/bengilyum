# Bengilyum

Bengilyum is a garden of lilies drawn out of text characters on a canvas. No two flowers are alike. Each one is generated from scratch, grows up from roots at the bottom of the screen, climbs slowly, and leaves through the top while new ones are already starting below.

Music changes how Bengilyum moves. Without any audio the garden keeps going on a slow pulse of its own.

The whole thing is a single HTML file. No build step, no dependencies, no network requests, nothing stored in the browser.

## Contents

- [Running it](#running-it)
- [Browser support](#browser-support)
- [Audio sources](#audio-sources)
- [Controls](#controls)
- [How it reacts to music](#how-it-reacts-to-music)
- [Life of a lily](#life-of-a-lily)
- [How it is drawn](#how-it-is-drawn)
- [Settings you can change](#settings-you-can-change)
- [Performance](#performance)
- [Privacy](#privacy)
- [License](#license)

## Running it

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then go to `http://localhost:8000`. The microphone and tab audio need the page to be on `https://` or `localhost`. Opening the file straight from disk works for everything else.

The interface text is in Turkish.

## Browser support

This table comes from which browser features each platform provides. It has not been tested on every device.

| Feature | Desktop Chrome, Edge | Desktop Safari, Firefox | iPhone, Android |
|---|---|---|---|
| Garden without audio | works | works | works |
| Tab audio (YouTube and the like) | works | not offered | not offered |
| Microphone | works | works | works, asks for permission |
| Music file | works | works | works |
| Demo beat | works | works | works |

Notes:

- **Tab audio** is only offered in desktop Chromium browsers, because other browsers do not hand over the audio of a shared tab. Elsewhere the icon is hidden.
- **iPhone:** the silent switch also mutes Web Audio, so a music file or the demo beat can be silent while the switch is on. The garden still reacts to it.
- **Rotating the phone** or resizing the window keeps the flowers that are already growing.

## Audio sources

| Icon | Source | Notes |
|---|---|---|
| Monitor | Tab audio | Pick a tab and tick "Share tab audio" in the browser's picker. |
| Microphone | Microphone | Picks up music playing in the room. |
| Note | Music file | Any audio or video file from your computer. A pause button appears next to the icons. |
| Bars | Demo beat | A small built-in synth loop at roughly 115 BPM. Good for trying things out. |

The icon of the active source is highlighted. Choosing another one replaces it.

## Controls

The icons sit in the top right corner and fade out after a few seconds without pointer movement, so they never cover the flowers. Moving the mouse or touching the screen brings them back.

| Key | Action |
|---|---|
| `H` | Hide or show the icons for good |
| `F` | Toggle fullscreen, where the browser allows it |
| `R` | Restart the garden |

The sliders icon opens two choices:

- **Color** (Renk): Rhythm Prism (the colors shift with the music), Cyber Orchid, Aurora, Amber and Ruby, Bioluminescent Night, Diamond Pink.
- **Detail** (Detay): Balanced, High, Ultra. This is the size of the characters, so Ultra means more, smaller characters and a heavier load.

## How it reacts to music

The audio is analysed in three bands: bass (25 to 150 Hz), mid (180 to 2400 Hz) and high (2800 to 11000 Hz).

- **Growth** speeds up with the bass, the mids and every detected kick. Stems and fibers rise faster, and flowers open faster.
- **Petals** open a little wider on strong bass, and a bright ring runs from the heart of a flower to its tips on every kick.
- **Leaves and fibers** flap and sway with the beat. Fiber tips slide back and forth along their own direction and flip direction on every kick.
- **High frequencies** make small four-armed stars flicker on the petals and in the air.
- **Climbing speed** follows the tempo. The app keeps the gaps between the last nine kicks and takes their median. At 75 BPM and below the flowers climb at their slowest, at 140 BPM and above at their fastest, and each kick adds a small push. When the beat stops, the speed eases back to the slowest within a few seconds.
- **Kick detection** is separate from how strongly the visuals react. The reaction strength is kept low on purpose (`AudioEngine.sensitivity`), so quiet music still registers as a beat.

## Life of a lily

1. **Born low.** A new lily appears near the bottom edge, in one of three to six columns depending on the width of the window. Its roots are pinned to the bottom of the screen.
2. **Stem and leaves grow.** The stem shoots up first, then the leaves and a few glowing fibers.
3. **It opens.** The petals unfold. The flower starts closed, like a bud.
4. **It climbs.** After the first bloom the stem keeps lengthening, so the flower rises toward the top. Leaves and fibers rise with it.
5. **The next one starts early.** When the newest lily in a column passes about the middle of the screen, a new one is born below it. A column holds at most two lilies at a time.
6. **It leaves.** The lily fades as it passes the top edge. If it has not left after 40 to 70 seconds, it wilts and fades where it is.

## How it is drawn

Every lily starts from a small random genome:

- number of petals (4, 6, 8 or 10) and the width of petals and sepals
- how pointed or rounded the tips are
- how much the petals cup, ruffle and curl back
- number of veins and number of stamens
- stamen length and spread, and the color of the anthers
- a color shift, so the same palette looks different on every flower
- overall size

Petals are sampled as curved surfaces. Each point is lit, rotated and projected onto a grid of character cells. Which character a cell gets depends on the material (petal, leaf, stem, stamen, smoke, sparkle) and on how bright it is. A blurred copy of the same image is drawn underneath as a soft glow, and the characters are drawn over it.

Behind the flowers there is slowly moving smoke, and glitter dust that drifts upward with the climb.

Building a lily and its stem is the expensive part, so the next one is prepared ahead of time and never more than one per frame.

## Settings you can change

Everything is in the script at the top of `index.html`. The ones worth trying:

| Setting | Default | What it does |
|---|---|---|
| `GARDEN_LILY_SIZE` | 0.22 to 0.40 | Size range of a flower |
| `GARDEN_BIRTH_HEIGHT` | -0.72 to -0.30 | Height where a flower is born (the screen runs from -0.89 to 0.89) |
| `GARDEN_SPAWN_HEIGHT` | -0.05 | How high the newest lily must be before the next one starts |
| `GARDEN_MAX_PER_COLUMN` | 2 | Most lilies alive in one column |
| `GARDEN_LIFE_SECONDS` | 40 to 70 | Longest a lily lives if it never reaches the top |
| `CLIMB_SLOW_RATE`, `CLIMB_FAST_RATE` | 0.025, 0.065 | Climb speed at slow and fast tempo, in screen units per second |
| `TEMPO_SLOW_BPM`, `TEMPO_FAST_BPM` | 75, 140 | Tempo range that maps to those two speeds |
| `FIBERS_PER_PLANT` | 14 | Number of glowing fibers per plant |
| `FIBER_LIGHT` | 0.5 | Brightness of the fibers; higher values wash out the flowers |
| `FIBER_SLIDE` | 0.12 | How far fiber tips slide on each beat |
| `AudioEngine.sensitivity` | 0.4 | How strongly the visuals react to the audio |

## Performance

Each frame loops over a lot of points in plain JavaScript on one thread. Ten or so lilies can be on screen at once.

Detail defaults to Ultra on desktop and to Balanced on phones and other small or touch screens. If it stutters, pick Balanced in the settings.

## Privacy

Everything runs in the page. Audio from the microphone, a tab or a file is analysed for loudness per frequency band and nothing else. It is not recorded, uploaded or stored.

## License

MIT. See [LICENSE](LICENSE).
