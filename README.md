# Math Techno Studio

A music workstation that runs in a browser, where every sound is a visible math formula.

![The studio playing a groove: the visualizer across the top, the groove browser on the left, the song timeline and the effect rack](screenshots/overview.png)

There are no samples and no recorded audio. A kick drum is a sine wave whose pitch falls. A hi-hat is random numbers multiplied by a curve that drops fast. You build a track by stacking formulas, and you shape it by changing the numbers inside them while they play.

## The idea

Short videos of people making techno from one-line formulas ("bytebeat") show that a few characters of math can produce a full rhythm. They also show the problem: the formulas are cryptic, and editing them by hand is trial and error.

Math techno studio keeps the formulas in plain sight and puts a control on every number.

- **Each layer shows its equation.** The numbers you can change are highlighted.
- **Each number has a slider.** Move it and the number changes inside the formula, the waveform plot redraws, and the sound changes at once.
- **Nothing is hidden.** Rhythm, melody, effects, swing and the final mix are all written out as math on the page.

The aim is a tool you can play like an instrument and read like a worked example.

## How a sound is made

The page computes each sample of audio, about 44,000 a second, from a shared clock:

```
t       = seconds since you pressed Play
beat    = t · tempo / 60
step    = ⌊beat · 4⌋          a sixteenth note
x       = seconds since a layer's last hit
```

A layer is a function of that clock. The kick, for example:

```
x        = beat mod 1
pitch(x) = 50 + 240 · e^(−38·x)
kick     = sin(2π · ∫pitch dx) · e^(−7·x)
```

![The layer editor for an acid bass: its formula with highlighted numbers, its waveform, and a slider for each number](screenshots/layer-editor.png)

*The editor for one layer. The highlighted numbers in the formula are the same values as the sliders below it.*

The four numbers (50, 240, 38, 7) are the kick's low pitch, pitch dive, dive speed and fade. Raise the dive and it clicks harder; lower the fade and the tail rings longer.

Rhythms come from formulas too. Many layers use a Euclidean pattern, which spreads a number of hits as evenly as possible across a number of steps:

```
hit when (step · hits) mod steps < hits
```

Melodies pick notes from a five-note scale using small integers:

```
note = scale[(step · a + ⌊step/4⌋ · b) mod 5]
```

The final output adds the layers, passes them through the effect chain, and soft-clips the result:

```
out = tanh(drive · effects(layer₁ + layer₂ + …))
```

That last curve, tanh, is the studio's logo.

## What is in it

| | Count | Examples |
|---|---|---|
| Layer types | 54 | Kick, acid bass, FM bell, plucked string, choir, rain, heartbeat, three bytebeats, and a layer where you type your own formula |
| Effects | 21 | Echo, reverb, filter sweep, bitcrush, wavefold, vowel filter, beat repeat |
| Grooves | 167 | Styles (house, techno, acid, hard, melodic, dub, electro, bytebeat), feelings (Joy, Fear, Awe), places (Thunderstorm, Deep sea) and scenes (Chase scene, Lullaby) |
| Scales | 23 | Minor pentatonic, Dorian, Hijaz, Whole tone |
| Visualizer styles | 54 | Tunnel, Kaleidoscope, Plasma, Julia, 3D terrain, 3D galaxy |
| Visualizer colour sets | 23 | Rainbow, Fire, Ocean, Synthwave |

## Parts of the screen

- **Top bar.** Play, tempo, tap tempo, metronome, drive, undo and redo, an A/B switch for comparing two versions, save, share and keyboard shortcuts.
- **Display.** Shows the output as a waveform, a frequency spectrum, or a visualizer that reacts to the sound. It can be enlarged.
- **Browser (left).** Two tabs, Grooves and Layers, with search, sorting, favourites and a preview of whatever you point at.
- **Song.** A timeline grid. Rows are layers, columns are sections of the track. Fill a box and that layer plays in that section. Swing, key shift and scale are set here.
- **Effects.** A rack in signal order. Each effect shows its formula when switched on. Drag to reorder.
- **Layers.** A mixer list (mute, solo, send to effects, volume, level) beside an editor for the selected layer: its formula, its waveform, and its sliders.

![The song timeline with coloured boxes for each layer and section, above the effect rack with Echo and Reverb switched on](screenshots/song-and-effects.png)

*The song timeline and the effect rack. A dot in a box means that layer has its own settings in that section.*

## Ways to make a track move

- **Waves.** Any slider can drift by itself on a slow sine. The editor shows the two values it moves between and a dot for where it is now.
- **Per-section settings.** A layer can have different slider values in different sections, such as a brighter filter in the drop.
- **Step mask.** Silence a layer on chosen sixteenth notes.
- **Duck on the beat.** Make a layer dip in volume on every beat so the kick comes through.
- **Pan and sends.** Place a layer left or right, and choose whether it goes through the effects.
- **Your own formula.** Type an expression using `t`, `beat`, `step`, `x`, `T`, four sliders (`a` to `d`) and functions such as `sin`, `exp`, `tanh`, `saw` and `noise`. Mistakes are reported in plain words.

## The visualizer

The display can show shapes and colours that react to the sound. There are 54 styles, including flat, round and 3D ones, with controls for colours, trails, zoom, spin, mirrors, line thickness and glow. Next and Previous step through the styles.

![Six visualizer styles: Tunnel, 3D terrain, Plasma, Mandala, Flow field and 3D spike ball](screenshots/visualizer-styles.png)

## Using it

1. Open the live site at https://benkohcc.github.io/math-techno-studio/ (or open `index.html` in a current desktop browser) and press Play (or Space).
2. Pick a groove in the browser on the left.
3. Select a layer and drag a slider, or drag a highlighted number in its formula.
4. Paint boxes in the Song grid to decide which layers play in each section.
5. Switch effects on in the rack.

On an iPhone, the silent switch must be off for sound to play.

## How it is built

- **One file.** The whole studio is a single HTML file of about 244 KB: markup, styles, code, icons and logo. It uses no libraries or frameworks.
- **One outside request.** It loads the IBM Plex fonts from Google Fonts and falls back to system fonts without a connection.
- **Sound.** The Web Audio API calls a function that fills each buffer sample by sample in plain JavaScript. Layer settings are updated every 128 samples; the output is stereo.
- **Formulas you type** are parsed by a small built-in compiler, not run as code, so a typed formula can only do arithmetic.
- **Saved data.** Favourites, your own grooves and display settings are kept in the browser's local storage. A whole track can be copied out as a text code and pasted back in to load it.

## Limits

- Audio is generated on the page's main thread, so a busy page or a slow device can cause crackles in heavy grooves.
- There is no export to an audio file and no MIDI input.
- Melody scales have five notes each.
- The step mask silences steps; it does not let you place individual notes.
- The grooves were composed and checked by code (each loads, stays within range and produces sound). They have not all been tuned by ear.
