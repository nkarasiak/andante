# Andante

A metronome that looks like the real thing, drawn in the manner of a 19th century engraving. The arm swings from side to side, and you drag its weight to set the tempo. It runs in the browser, on a phone or a computer.

**[Open the metronome](https://nkarasiak.github.io/andante/)**

<p>
<img src="screenshots/metronome.webp" width="270" alt="The metronome at 76, Andante, its arm swung to the right">
<img src="screenshots/focus.webp" width="270" alt="The focus mode at night: only the metronome, at 120, Allegro">
<img src="screenshots/score.webp" width="270" alt="The score at 120, Allegro, in 3/4 with triplets">
</p>

*The metronome, the focus mode in dark, and the score.*

## Use

It opens on the metronome: the arm reaches a side on each beat. Tap the metronome or the play button to start. The score, where you set accents and silent beats, is one tap away.

| To change | Do this |
|---|---|
| Tempo, 30 to 240 | Drag the weight of the metronome (down is faster), tap − or + (hold to go faster), slide the ruler of the score, or tap **Tap tempo** in time |
| Tempo name | Tap the Italian name |
| Beats in the bar, 1 to 8 | Tap the time signature, or the row of beats under the metronome |
| Accent | On the score, tap a note. Accented beats ring a small bell |
| Bell of the accents | Tap the bell at the top to mute it, or to bring it back |
| Silence a beat | Press and hold a note. Tap it to bring it back |
| Note values | Whole, half, quarter, eighths, triplets or sixteenths |
| Theme | Tap the sign in the upper left corner: light, dark, then pure black for an OLED screen. Until then it follows the system |
| Metronome or score | Tap the note, or the small metronome, at the top |
| Focus | Tap the sign in the upper right corner: full screen, with only the metronome, its tempo and its name, and the screen stays on. It starts at once; tap the metronome to stop and start. Tap the sign again, or press Esc, to leave |

The screen also stays on while the metronome plays.

On a keyboard: Space starts and stops, the arrow keys change the tempo (with Shift, by 10), T taps the tempo, M silences the selected beat.

## On a phone

Open the link and choose **Add to Home screen** in the browser menu (on an iPhone, in the share menu). It then opens as an app, without the browser around it.

## Settings in the link

The address always holds the current settings, so you can bookmark or share them:

```
https://nkarasiak.github.io/andante/#bpm-120-beats-3-notes-triplets-accents-1-3-silent-2
```

| Key | Values | If left out |
|---|---|---|
| `bpm` | 30 to 240 | 76 |
| `beats` | 1 to 8 | 4 |
| `notes` | `whole`, `half`, `quarter`, `eighths`, `triplets`, `sixteenths` | `quarter` |
| `accents` | beat numbers, or `none` | 1 |
| `silent` | beat numbers | none |

A query string works too: `?bpm=120&beats=3&notes=triplets&accents=1,3`.

## How it works

One HTML file, with no dependencies and no build step. The manifest and the icon are only there to install it on a phone. Open `index.html` to run it.

- The metronome and the score are drawn in code on a canvas: paper, case, figures, clef and notes.
- Every tick is booked ahead on the Web Audio clock, and the picture follows that same clock.
- Settings are kept in the link and in the browser's local storage. Nothing is sent anywhere.

## Credits

Designed and coded with [Claude](https://claude.ai). Lettering in Noto Serif and Noto Serif Display, under the [SIL Open Font License](fonts/OFL.txt). The code is under the [MIT License](LICENSE).
