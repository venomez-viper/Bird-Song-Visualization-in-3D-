# Bird Song Visualization in 3D

<p align="center">
  <img src="screenshots/blackbird.png" width="32%" alt="Blackbird constellation">
  <img src="screenshots/nightingale.png" width="32%" alt="Nightingale constellation">
  <img src="screenshots/robin.png" width="32%" alt="Robin constellation">
</p>
<p align="center"><em>Blackbird &nbsp;&nbsp;|&nbsp;&nbsp; Nightingale &nbsp;&nbsp;|&nbsp;&nbsp; Robin</em></p>

I got obsessed with a simple question: what does a bird song actually look like?

Not a waveform. Not a flat spectrogram. But the actual geometry of it, the shape a melody makes as it moves through frequency space over time. So I built this.

Inspired by the work of Lucio Arese and his Seeing Birdsong project at lucioarese.net/portfolio_page/visual-birds, which first showed me that bird song could be read as spatial geometry. His approach of treating each verse as a 3D network of points made me want to build something that did this in real time from live audio.


## What you are looking at

When a bird sings, its voice traces a path through three dimensions simultaneously. This visualizer maps that path in real time:

Left to right is time. The scene fills over a 16 second window as the song plays out.

Bottom to top is frequency, on a logarithmic scale, exactly how your ear actually perceives pitch. Each octave gets equal visual space.

Closer to you is amplitude. Louder moments push toward the viewer, quieter ones sit further back.

Color maps the spectral band, from deep violet at 400 Hz through cyan and green to near white at 12 kHz.

Every dot is a real FFT peak detected from the audio. Nothing is placed randomly. If you see a dot somewhere, it is because the bird actually sang at that frequency, at that moment in time, at that loudness. The scene is a direct geometric translation of the song.


## The traveling line

There is one line in the scene. It moves.

Every 80 milliseconds the visualizer reads the full frequency spectrum and finds the dominant note the bird is singing right now. The line travels from wherever the previous dominant note was to wherever this new one is. Slowly, so you can follow it.

As the line travels, every connection it has made stays visible as a faint trace. Over the course of a song, these traces build into a constellation, the complete map of how that bird moved through frequency space. No two birds make the same shape. A wren's rapid machine gun bursts create a dense horizontal band high up in the scene. A blackbird's long arching phrases sweep slowly through the middle frequencies. A nightingale's trills pull the line up and down in tight rapid zigzags.

The line is not decorative. It is the melody, drawn.


## The mathematics

The frequency axis uses a true logarithmic mapping. The formula is:

```
Y = (log(hz) - log(400)) / (log(12000) - log(400)) * 4.0 - 2.0
```

This means every octave takes up exactly the same vertical space, which is how pitch actually feels to a human ear. The tick marks are at the ISO third octave band centers used in acoustic engineering.

For detecting which frequency is currently dominant, the visualizer uses the Harmonic Product Spectrum algorithm rather than simply finding the loudest FFT bin. The reason is that bird vocal tracts often filter the fundamental frequency and amplify its overtones, so the loudest bin can be the 2nd or 3rd harmonic rather than the note itself. HPS multiplies the magnitudes at f, 2f, 3f, 4f and 5f, and the true fundamental peaks there even when quieter than its harmonics.

When a note is active, other live dots in the scene grow larger if they are harmonically related. The size of each dot encodes how closely its frequency matches any integer multiple of the current fundamental. A dot at exactly twice the fundamental frequency scores near 1.0 and grows to maximum size. One at 2.3 times stays small. The line targets the closest dot within one musical semitone of the dominant frequency, so the precision of the tracking is musically meaningful, not arbitrary.


## Why the frequency axis is logarithmic

Human hearing is not linear. Going from 400 Hz to 800 Hz feels like the same interval as going from 4000 Hz to 8000 Hz, one octave each, one doubling of pitch. If frequency were mapped linearly almost all of a bird's song would be crammed into a tiny slice near the top of the scene. Log scale gives each octave equal space, which is how music actually feels to a listener.


## Harmonics

When a dot lights up as the dominant note, other dots in the scene also grow bigger. These are the harmonics, integer multiples of the fundamental frequency. If a bird is singing at 2000 Hz, its voice physically contains energy at 4000 Hz, 6000 Hz, 8000 Hz, and so on. The syrinx generates these overtones as a physical consequence of how it vibrates. Every note is a harmonic series, not a single pure frequency.


## The birds

Eight species chosen to cover a wide range of singing strategies.

**Blackbird** (1.8 to 5.5 kHz). One of the most musical voices in the British countryside. Sings in long unhurried phrases with a rich fluted tone. Its path through frequency space sweeps slowly, leaving gentle arcs.

**Nightingale** (1.0 to 9.0 kHz). Covers more frequency range than almost any other European bird. Famous for singing at night. Its trills and rapid crescendos create vertical zigzag patterns in the scene, the line jumping through nearly three octaves. The synthesizer cycles through four phrase types drawn from its actual repertoire: slow fluted sweeps through the low register, rapid high-frequency trills, crescendo bursts that climb across two octaves, and the abrupt staccato stabs in the upper range that the nightingale is known for.

**Robin** (2.9 to 7.3 kHz). The thin high melancholy song of winter mornings. Short descending slurs, each one a small falling arc.

**Wren** (3.1 to 8.5 kHz). Astonishing volume for such a small bird. Sings in dense rapid bursts so fast the line barely has time to move before the next note arrives. Creates tight clustered patches in the upper frequencies. Random timing jitter is applied to each note within a burst so they never fall on a mechanical grid. A vibrato tail at the end of each phrase catches the trembling quality of a wren holding the last note of a run.

**Song Thrush** (1.5 to 8.0 kHz). Famously repeats each phrase two or three times before moving on. You can see this in the visualization as the line revisiting the same position.

**Chaffinch** (1.8 to 5.2 kHz). A structured three part song with a clear descending run and a flourish at the end. Each repetition makes the same shape.

**Skylark** (2.0 to 5.0 kHz). Sings continuously for minutes without pause, hovering high in the air. The scene fills steadily with an almost unbroken ribbon of points.

**Goldfinch** (2.0 to 7.0 kHz). Liquid and chattering, with sudden upward sweeps. The line climbs fast. A 14 Hz vibrato is applied to each note, faster than most birds, which produces the liquid trembling quality that makes the goldfinch immediately recognizable even at a distance.


## Real audio

The visualizer first fetches a real field recording from Xeno-canto, a database of hundreds of thousands of licensed bird recordings contributed by ornithologists around the world. Recordings are filtered to quality grade A and under 40 seconds. If the fetch fails or times out, a synthesizer takes over.

The synthesizer is not a simple tone generator. Every note passes through a resonant bandpass filter tuned to that note's own frequency. This is the same principle behind how a bird's syrinx shapes its voice: the vocal tract does not produce all frequencies equally, it resonates most strongly at the frequency being sung and suppresses others. A second oscillator, tuned about six cents sharp, mixes in at low volume behind the main tone. That slight detuning is the wavering you hear in any real singing voice, the natural imprecision that separates a living sound from a pure sine wave. At the start of each note, a short burst of filtered noise fires and fades within 25 milliseconds. That is the breath transient, the tiny airflow onset before the vocal cords engage, which is what gives a bird note its attack rather than just fading in from nothing.

The filter Q, note duration, timing jitter, vibrato rate, and phrase rhythm are set individually for each of the eight species based on their documented vocal behavior.


## Microphone

Click the microphone button and sing, whistle, or play any instrument. The same visualization runs on your voice. You will see immediately how different vocal sounds make different shapes in frequency space. Sustained vowels create horizontal bands, consonants make brief bursts, vibrato creates vertical oscillation.


## Controls

Select a bird from the left panel. Click again to stop. The play button at the top remembers the last bird. Drag anywhere to orbit the scene in 3D. Scroll to zoom. The scene rotates slowly on its own and drag overrides it.


## Running it

Open `index.html`. No server, no build step, no dependencies to install. One file.

Chrome and Edge work best. Firefox is fine. Safari may need one click on the canvas to unlock audio.


## Credits

Inspired by Seeing Birdsong by Lucio Arese (lucioarese.net/portfolio_page/visual-birds), a data visualization framework that transforms bird vocalizations into spatial geometry. His idea of reading birdsong as a 3D network of points is the foundation this project builds on.

Bird recordings from Xeno-canto (xeno-canto.org), licensed under Creative Commons by the individual recordists.


## The question that started this

Why do different birds have such different songs? Not the evolutionary answer, that is well studied. I mean the geometric answer. What shape is a wren versus a blackbird? What does a nightingale's famous complexity actually look like when you stop listening and start watching?

That is what this is for.
