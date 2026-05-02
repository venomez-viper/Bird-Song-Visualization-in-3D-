# Bird Song Visualization in 3D

I got obsessed with a simple question: what does a bird song actually look like?

Not a waveform. Not a flat spectrogram. But the actual geometry of it — the shape a melody makes as it moves through frequency space over time. So I built this.

---

## What you are looking at

When a bird sings, its voice traces a path through three dimensions simultaneously. This visualizer maps that path in real time:

- Left to right is **time** — the scene fills over a 16 second window as the song plays out
- Bottom to top is **frequency** — on a logarithmic scale, exactly how your ear actually perceives pitch. Each octave gets equal visual space.
- Closer to you is **amplitude** — louder moments push toward the viewer, quieter ones sit further back
- **Color** maps the spectral band, from deep violet at 400 Hz through cyan and green to near-white at 12 kHz

Every dot is a real FFT peak detected from the audio. Nothing is placed randomly. If you see a dot somewhere, it is because the bird actually sang at that frequency, at that moment in time, at that loudness. The scene is a direct geometric translation of the song.

---

## The traveling line

There is one line in the scene. It moves.

Every 80 milliseconds the visualizer reads the full frequency spectrum and finds the loudest peak — the dominant note the bird is singing right now. The line travels from wherever the previous dominant note was to wherever this new one is. Slowly, so you can follow it.

As the line travels, every connection it has made stays visible as a faint trace. Over the course of a song, these traces build into a constellation — the complete map of how that bird moved through frequency space. No two birds make the same shape. A wren's rapid machine-gun bursts create a dense horizontal band high up in the scene. A blackbird's long arching phrases sweep slowly through the middle frequencies. A nightingale's trills pull the line up and down in tight rapid zigzags.

The line is not decorative. It is the melody, drawn.

---

## Why the frequency axis is logarithmic

Human hearing is not linear. Going from 400 Hz to 800 Hz feels like the same interval as going from 4000 Hz to 8000 Hz — one octave each, one doubling of pitch. If frequency were mapped linearly, almost all of a bird's song would be crammed into a tiny slice near the top of the scene. Log scale gives each octave equal space, which is how music actually feels to a listener.

The tick marks on the Y axis are at 400, 500, 630, 800, 1000, 1250, 1600, 2000, 2500, 3150, 4000, 5000, 6300, 8000, 10000 and 12000 Hz — the standard ISO third-octave band centers. These are the same frequency references used in acoustic engineering and hearing science.

---

## Harmonics

When a dot lights up as the dominant note, other dots in the scene also grow bigger. These are the harmonics — integer multiples of the fundamental frequency. If a bird is singing at 2000 Hz, its voice physically contains energy at 4000 Hz (2x), 6000 Hz (3x), 8000 Hz (4x), and so on. The syrinx, the bird's vocal organ, generates these overtones as a physical consequence of how it vibrates. Every note is a harmonic series, not a single pure frequency.

The dot size encodes how strongly related each live dot is to the current dominant frequency. A dot at exactly 2x the dominant frequency gets large. One at 2.3x stays small. This is not a visual effect — it reflects real acoustic structure in the signal.

---

## The birds

Eight species, chosen to cover a wide range of singing strategies:

**Blackbird** (1.8 to 5.5 kHz) — One of the most musical voices in the British countryside. Sings in long unhurried phrases with a rich fluted tone. In this visualizer, its path through frequency space sweeps slowly, leaving gentle arcs.

**Nightingale** (1.0 to 9.0 kHz) — Covers more frequency range than almost any other European bird. Famous for singing at night. Its trills and rapid crescendos create vertical zigzag patterns in the scene, the line jumping up and down through nearly three octaves.

**Robin** (2.9 to 7.3 kHz) — The thin, high, melancholy song of winter mornings. Short descending slurs, each one a small falling arc.

**Wren** (3.1 to 8.5 kHz) — Astonishing volume for such a small bird. Sings in dense rapid bursts, so fast the line barely has time to move before the next note arrives. Creates tight clustered patches in the upper frequencies.

**Song Thrush** (1.5 to 8.0 kHz) — Famously repeats each phrase two or three times before moving on. You can see this in the visualization as the line revisiting the same position, the same dot illuminating multiple times.

**Chaffinch** (1.8 to 5.2 kHz) — A structured three-part song with a clear descending run and a flourish at the end. Each repetition makes the same shape.

**Skylark** (2.0 to 5.0 kHz) — Sings continuously for minutes without pause, hovering high in the air. The scene fills steadily with an almost unbroken ribbon of points.

**Goldfinch** (2.0 to 7.0 kHz) — Liquid, chattering, with sudden upward sweeps. The line climbs fast.

---

## Real audio

The visualizer first fetches a real field recording from Xeno-canto, a database of hundreds of thousands of licensed bird recordings contributed by ornithologists around the world. Recordings are filtered to quality grade A and under 40 seconds. If the fetch fails or times out, a synthesizer takes over — built on the Web Audio API, using the documented frequency ranges, call rhythms and harmonic structure of each species.

The status shows which mode you are in.

---

## Microphone

Click the microphone button and sing, whistle, or play any instrument. The same visualization runs on your voice. You will see immediately how different vocal sounds make different shapes in frequency space — sustained vowels create horizontal bands, consonants make brief bursts, vibrato creates vertical oscillation.

---

## Controls

Select a bird from the left panel. Click again to stop. The play/stop button at the top remembers the last bird. Drag anywhere to orbit the scene in 3D. Scroll to zoom. The scene rotates slowly on its own — drag overrides it.

---

## Running it

Open `index.html`. No server, no build step, no dependencies to install. One file.

Chrome and Edge work best. Firefox is fine. Safari may need one click on the canvas to unlock audio.

---

## The question that started this

Why do different birds have such different songs? Not the evolutionary answer — that's well studied. I mean the geometric answer. What shape is a wren versus a blackbird? What does a nightingale's famous complexity actually look like when you stop listening and start watching?

That is what this is for.
