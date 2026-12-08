# Tenor Fretboard Maps

**An app for learning the tenor guitar (or banjo) fretboard.**

**Open it: [drmarsden.github.io/Tenor-Guitar-Maps](https://drmarsden.github.io/Tenor-Guitar-Maps/)**

Tenor Fretboard Maps draws the neck of a four-string tenor guitar tuned C G D A and puts names on what a player's hands already know. Fret a shape on the drawn neck and the page names it: the chord, its inversion, and what it does in the chosen key. Or start from the key and see every chord shape, every double stop on a pair of strings, and every scale position laid out on the neck. A drill tab tests note names, intervals, scale degrees and chords.

It is one self-contained HTML file. Nothing needs to be installed or run, and it works in any current desktop or tablet browser.

Built by Steve Marsden (Stephen F. Austin State University) with Claude, for a player who learned the tenor guitar by analogy from other fifths instruments and wanted names for the shapes.

---

## Running it

Use the live copy at [drmarsden.github.io/Tenor-Guitar-Maps](https://drmarsden.github.io/Tenor-Guitar-Maps/), or open `index.html` in a browser. To host it elsewhere, place the file on any static web host, or turn on GitHub Pages for this repository (Settings → Pages → deploy from the `main` branch).

The page loads two typefaces from Google Fonts. Without a network connection it still works, with system fonts.

## The instrument

The neck is a tenor guitar in fifths with a low C: **C3 G3 D4 A4**, the same pitches as a viola. Every pair of neighboring strings is a fifth apart. A tenor banjo in standard C G D A tuning has the same notes in the same places; set the frets to match the neck (17 or 19 on most).

Under **Instrument and display** a player can set:

- **Frets on the neck**, from 12 to 24. It starts at 19.
- **String order.** High A on top, as in tab, or low C on top, as the neck looks from the player's seat.
- **Hand reach for shapes**, 4 or 5 frets. Chord shapes, double stops and scale positions are all limited to it.
- **Every note name on the neck**, faintly, behind the dots.
- **Sound** on or off.

Dots can show note names or numbers. Numbers mean the chord tone in the chord views (1, 3, 5, ♭7, 9) and the scale degree in the scale views.

Colors follow the note's role: red for the root, blue for the third, gold for the fifth, purple for the seventh, green for a second, fourth, sixth or ninth.

## Name it

Tap one fret per string, the way the shape is played. Tapping the same spot again mutes that string, and the strip left of the nut is the open string. The page reads whatever is fretted:

- **One note**: its name and its degree in the key.
- **Two notes**: the interval, spelled properly (a major sixth, a diminished seventh), and every chord in the key that holds both notes, with the role each note plays in it.
- **Three or four notes**: the chord name with its bass note (`G7/F`), the inversion, what it does in the key, and other names the same notes can go by (`C6` is also `Am7/C`).

What a chord does in the key is read in this order: a chord of the key (`vi7`); in a minor key, a chord from the harmonic minor (`V7`, `vii°7`); in a major key, a chord borrowed from the parallel minor (`♭VII`, `iv`); a secondary dominant (`V7/ii`); or outside the key (`♭III`).

Below the readout, the page lists the note on each string and its role, the interval between each pair of neighboring strings with the fret difference that makes it, and, for a chord, the major keys it belongs to.

The page names 17 chord types: major, minor, seventh, major seventh, minor seventh, sixth, minor sixth, sus2, sus4, 7sus4, diminished, diminished seventh, half-diminished, augmented, add9, ninth and minor ninth.

## Chords

Pick a chord from the key's chords, as triads or sevenths, or pick any root and any of the 17 types. In a minor key the major V and the diminished vii° from the harmonic minor are offered too.

Every place the chord's notes fall is lit on the neck. Below, a strip of chord boxes shows every shape of the chord within the hand's reach, ordered up the neck, with the low C string on the left. Each box is labeled with its frets (`5 0 3 2`), its inversion, and any tone it leaves out. Tapping a box shows it on the neck and strums it.

A shape qualifies when:

- every sounding note is a chord tone;
- the chord's defining tones are present (the fifth may be left out, and a ninth chord may leave out its root);
- the fretted notes fit within the hand's reach;
- all four strings sound. **Add three-string shapes** also allows the C or the A string to be muted;
- open strings are used only when no fretted note is above the seventh fret.

**Root in the bass only** narrows the list to root-position shapes.

## Double stops

Choose a pair of strings: C–G, G–D or D–A, or a pair a string apart, C–D or G–A. Then choose one of two views:

- **Chord tones.** Every pair of the chosen chord's notes on the two strings within reach, and open strings against any note up to the seventh fret. They are grouped as thirds and tenths, sixths, fourths and fifths, octaves, and sevenths and seconds, and drawn on the neck as links colored by interval.
- **Harmonized scale.** Each note of the key's scale on the lower string, with the note a 3rd, 4th, 5th or 6th above it on the next string up, or an octave or 10th above it a string over, wherever the two fit within reach. They run up the neck as a numbered series. **Play the run** plays them in order, and the step buttons or the arrow keys walk through them.

A reference card spells out the rule a fifths neck runs on: on neighboring strings, the upper note's fret against the lower note's fret fixes the interval anywhere on the neck.

| Upper fret vs lower | −4 | −3 | −2 | −1 | 0 | +1 | +2 | +3 | +4 | +5 |
|---|---|---|---|---|---|---|---|---|---|---|
| Neighboring strings | m3 | M3 | P4 | TT | P5 | m6 | M6 | m7 | M7 | P8 |

| Upper fret vs lower | −2 | −1 | 0 | +1 | +2 | +3 |
|---|---|---|---|---|---|---|
| A string apart | P8 | m9 | M9 | m10 | M10 | P11 |

## Scales

Twelve scales, each from the key's tonic: major, Dorian, Phrygian, Lydian, Mixolydian, natural minor, Locrian, harmonic minor, melodic minor (the rising form), major pentatonic, minor pentatonic and blues. Each shows its notes with degree numbers, its formula and its steps, and the modes say which major scale they share notes with.

The **position** slider boxes the scale into one hand position. Open position takes the open strings and the frets up to one beyond the hand's reach. Every other position starts at a fret and runs the hand's reach plus one, for a stretch. Notes outside the box dim. **Play** plays the position, or, on the whole neck, two octaves up from the lowest tonic on the neck.

## Drill

Five drills, each over a chosen stretch of the neck (open to 5, 7 or 12, or the whole neck):

- **Name the note** at a marked spot.
- **Find the note**: tap every place a named note falls.
- **Name the double stop**: two marked spots on neighboring strings or a string apart. Each is also played. The answer explains the shape (on neighboring strings, the upper note one fret higher is always a minor sixth).
- **Name the degree** of a marked note in the key.
- **Name the chord**: a shape of one of the key's chords is shown and strummed.

Wrong answers are shown with the right one, and the page waits for **Next**. Right answers move on by themselves. Questions that were missed come up more often.

## Sound

Notes are synthesized as a plucked string (the Karplus–Strong method) in the browser. A plain Karplus–Strong string drifts out of tune on high notes, because its delay line can only be a whole number of samples long. The page measures that error for each note and corrects it with the playback rate. Tested at 44.1 and 48 kHz, every note on the neck is within one and a half cents of equal temperament at A440.

## Known limits

- **Shapes are found by rule.** The page lists every shape that meets the rules above. It does not know which ones are the standard shapes, and some will be awkward for a given hand. Shapes with a muted inside string are not shown.
- **Seventeen chord types.** Elevenths, thirteenths, altered dominants and other less common chords come out as "No standard name," or under a simpler name that fits the same notes.
- **Name it needs the root.** A shape is named only from a root among its notes. Rootless ninth shapes appear in the Chords tab, but are read as some other chord in Name it.
- **Minor keys use the natural minor** for their chords and harmonized double stops, with the harmonic minor's V and vii° offered alongside.
- **The sound is synthesized.** It is close enough to check notes and shapes by ear, but it is not a recorded tenor guitar.
- **No listening.** The page does not hear the player.
- **Phones.** The neck needs about 900 pixels of width, so on a phone or a tablet held upright it scrolls sideways. It is designed for tablets held sideways and larger screens.

## Technical notes

- Everything is in a single `index.html`: inline CSS and JavaScript, with no build step and no libraries.
- The music logic sits in its own script block, `<script id="core">`. It never touches the page, so it can be loaded and tested on its own, for instance in Node.
- The tuning is the array `TUNE`, in MIDI note numbers (`[48, 55, 62, 69]`), at the top of that block. Changing it retunes the neck, the chord naming and the shape search. The double-stop reference card and the interval drill assume strings a fifth apart.
- Notes are spelled from the key. Chord tones are spelled by letter from the chord's root, so a diminished seventh reads `G♯ B D F` and not `G♯ B D E♯`.
- The shape search tries every combination of open, fretted and muted strings and filters it by the rules above. It takes about 15 milliseconds.
- Fret spacing on the drawing mixes true equal-tempered spacing with even spacing, so high frets stay wide enough to tap.
- Each view has its own address (`#name-it`, `#chords`, `#double-stops`, `#scales`, `#drill`).
- The key and settings are kept in `localStorage`. Drill scores are not kept. The page works the same without storage.

## License

MIT. See [LICENSE](LICENSE).
