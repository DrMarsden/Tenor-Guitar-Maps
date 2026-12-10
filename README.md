# Tenor Fretboard Maps

**An app for learning the tenor guitar (or banjo) fretboard.**

**Open it: [drmarsden.github.io/Tenor-Guitar-Maps](https://drmarsden.github.io/Tenor-Guitar-Maps/)**

Tenor Fretboard Maps draws the neck of a four-string tenor guitar, tuned C G D A or retuned to G D A E, G D A D, D G B E or a tuning of your own, right- or left-handed, and puts names on what a player's hands already know. Fret a shape on the drawn neck and the page names it: the chord, its inversion, and what it does in the chosen key. Or start from the key and see every chord shape, every double stop on a pair of strings, and every scale position laid out on the neck. Paste a tune in ABC and step through it with every note named against the chord under it, double stops under the beats, and tab to copy. A drill tab tests note names, intervals, scale degrees and chords.

It is one self-contained HTML file. Nothing needs to be installed or run, and it works in any current desktop or tablet browser.

Built by Steve Marsden (Stephen F. Austin State University) with Claude, for a player who learned the tenor guitar by analogy from other fifths instruments and wanted names for the shapes.

---

## Running it

Use the live copy at [drmarsden.github.io/Tenor-Guitar-Maps](https://drmarsden.github.io/Tenor-Guitar-Maps/), or open `index.html` in a browser. To host it elsewhere, place the file on any static web host, or turn on GitHub Pages for this repository (Settings → Pages → deploy from the `main` branch).

The page loads two typefaces from Google Fonts. Without a network connection it still works, with system fonts.

## The instrument

The neck starts as a tenor guitar in fifths with a low C: **C3 G3 D4 A4**, the same pitches as a viola. A tenor banjo in standard C G D A tuning has the same notes in the same places; set the frets to match the neck (17 or 19 on most).

**Tuning**, at the top of the page, offers four presets:

| Preset | Pitches | |
|---|---|---|
| C G D A | C3 G3 D4 A4 | standard tenor |
| G D A E | G2 D3 A3 E4 | Irish tenor, an octave below a fiddle |
| G D A D | G2 D3 A3 D4 | Irish bouzouki |
| D G B E | D3 G3 B3 E4 | Chicago, a guitar's top four strings |

Under **Instrument and display**, each string can be tuned up or down a half step at a time for any other four-string tuning. Everything on the page follows the tuning: the note names, chord names and shapes, double stops, scales, tune placement, drills, and the double-stop reference card. When two strings share a name, as in G D A D, the page calls them the low and high D, and writes the higher one as `d` in tight spots and in tab.

Also under **Instrument and display**, a player can set:

- **Frets on the neck**, from 12 to 24. It starts at 19.
- **Handedness.** Left-handed mirrors the neck, with the nut on the right, and mirrors the chord boxes.
- **String order.** The highest string on top, as in tab, or the lowest on top, as the neck looks from the player's seat. A left-handed player on an instrument strung right-handed sees the highest string on top.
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

Every place the chord's notes fall is lit on the neck. Below, a strip of chord boxes shows every shape of the chord within the hand's reach, ordered up the neck, with the lowest string on the left (on the right when left-handed). Each box is labeled with its frets (`5 0 3 2`), its inversion, and any tone it leaves out. Tapping a box shows it on the neck and strums it.

A shape qualifies when:

- every sounding note is a chord tone;
- the chord's defining tones are present (the fifth may be left out, and a ninth chord may leave out its root);
- the fretted notes fit within the hand's reach;
- all four strings sound. **Add three-string shapes** also allows the C or the A string to be muted;
- open strings are used only when no fretted note is above the seventh fret.

**Root in the bass only** narrows the list to root-position shapes.

## Double stops

Choose a pair of neighboring strings (C–G, G–D or D–A in standard tuning), or a pair a string apart (C–D or G–A). Then choose one of two views:

- **Chord tones.** Every pair of the chosen chord's notes on the two strings within reach, and open strings against any note up to the seventh fret. They are grouped as thirds and tenths, sixths, fourths and fifths, octaves, and sevenths and seconds, and drawn on the neck as links colored by interval.
- **Harmonized scale.** Each note of the key's scale on the lower string of the pair, with the note a 3rd, 4th, 5th, 6th, octave or 10th above it on the upper string, wherever the two fit within reach. They run up the neck as a numbered series. Pairs where the chosen interval never fits are greyed out, and the page moves to a pair where it does. In standard tuning, 3rds through 6ths fall on neighboring strings and octaves and 10ths a string apart; in D G B E, 6ths fit both on neighboring strings and on strings a string apart. **Play the run** plays them in order, and the step buttons or the arrow keys walk through them.

A reference card spells out the rule: on strings a given distance apart, the upper note's fret against the lower note's fret fixes the interval anywhere on the neck. The card is worked out from the tuning, one row for each distance between strings. In C G D A it reads:

| Upper fret vs lower | −4 | −3 | −2 | −1 | 0 | +1 | +2 | +3 | +4 | +5 |
|---|---|---|---|---|---|---|---|---|---|---|
| Neighboring strings | m3 | M3 | P4 | TT | P5 | m6 | M6 | m7 | M7 | P8 |

| Upper fret vs lower | −2 | −1 | 0 | +1 | +2 | +3 |
|---|---|---|---|---|---|---|
| A string apart | P8 | m9 | M9 | m10 | M10 | P11 |

## Scales

Twelve scales, each from the key's tonic: major, Dorian, Phrygian, Lydian, Mixolydian, natural minor, Locrian, harmonic minor, melodic minor (the rising form), major pentatonic, minor pentatonic and blues. Each shows its notes with degree numbers, its formula and its steps, and the modes say which major scale they share notes with.

The **position** slider boxes the scale into one hand position. Open position takes the open strings and the frets up to one beyond the hand's reach. Every other position starts at a fret and runs the hand's reach plus one, for a stretch. Notes outside the box dim. **Play** plays the position, or, on the whole neck, two octaves up from the lowest tonic on the neck.

## Tune

Paste a tune in [ABC notation](https://abcnotation.com/), the plain-text format The Session and most folk tune collections use, and step through it note by note. A paste with several tunes, each starting with `X:`, gives a list to choose from. Pasting replaces the tune you have; one tune is kept at a time. A traditional hornpipe, *Off To California*, is loaded to start.

**Octave.** Guitar-family music is written an octave above where it sounds, so the page reads a tune an octave down when the whole tune fits the neck that way. Otherwise it uses the octave that fits the most notes. The octave buttons override it.

**Where each note goes.** Most notes on the tenor sit in two or three places. The page chooses a string and fret for every note, and a hand position (the fret under the index finger), by weighing the whole tune at once with a Viterbi search. It keeps the hand inside a box as wide as the reach setting, allows a one-fret stretch either way at a price, and charges for moving the hand, for crossing strings, and for one finger hopping between strings. Open strings fit any position. The result is one reasonable reading, not a rule.

**Each note** is labeled with its name or its scale degree, and colored by its role in the chord under it: root, 3rd, 5th, 7th, or another chord tone. Notes outside the chord are gray, and the readout calls them passing notes or neighbor notes when they move that way. The readout also gives the bar and beat, the degree in the key, the chord with its numeral, and the string, fret and hand position. On the neck, the current note is ringed and the rest of its bar is shown faintly.

**Chords** come from the chord symbols in the ABC (`"G"`, `"D7"`, `"Bm7b5"`, `"G/B"` and the rest of the 17 types). When a tune has none, the page suggests a chord for each half bar from the melody notes, choosing among the I, ii, iii, IV, V and vi chords of the key signature. It favors the home chord and the chords on the fourth and fifth, and keeps a chord when the melody allows. Suggested chords are marked as suggested.

**Double stops on the beats.** For a melody note on a beat that is a chord tone, the page adds a chord tone on the next string down, inside the hand's position (a fret's stretch at most) or open. It prefers a 3rd or 6th below, then a 4th or 5th, then an octave. There is none under a note on the lowest string or under a note outside the chord. The double stops sound with the melody when they are turned on.

**Nearest chord shape** outlines, in dashed rings, the shape of the current chord closest to where the hand is, preferring one that holds the melody note.

**Moving through it.** The buttons under the neck step a note or a bar at a time; so do the arrow keys. **Play from here** plays at the chosen tempo, and tapping any note in the bars below jumps to it. The bars show every note, with its role's color underneath and the chords above, with the repeats written out.

**Tab.** The same placement as tab, four bars to a line, with chord names above and the repeats written out. **Copy the tab** puts it on the clipboard.

While the Tune tab is open, the key at the top follows the tune.

### What the ABC reader handles

The reader is the one from [Dulcimer Chord Maps](https://github.com/DrMarsden/dulcimer-maps), changed to keep each note's letter so names are spelled as the ABC spells them. It handles the parts of ABC that ordinary fiddle tunes use:

- keys and modes (`K:G`, `K:Em`, `K:Ador`, `K:Dmix` and so on), and accidentals that carry through the bar;
- note lengths, broken rhythm (`>` and `<`), triplets and other tuplets, and ties, including ties across bar lines;
- rests;
- repeats and first and second endings, which are written out in order;
- pickup bars, counted from the end of the bar so the beats fall correctly;
- chord symbols in quotes, including slash chords;
- collections of several tunes, each starting with `X:`.

Grace notes, decorations and ornaments are skipped. Where the music has a chord (`[GBd]`), the page takes its top note. Tunes written in more than one voice are not supported.

## Drill

Five drills, each over a chosen stretch of the neck (open to 5, 7 or 12, or the whole neck):

- **Name the note** at a marked spot.
- **Find the note**: tap every place a named note falls.
- **Name the double stop**: two marked spots on neighboring strings or a string apart. Each is also played. The answer explains the shape (in C G D A, on neighboring strings, the upper note one fret higher is always a minor sixth).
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
- **Tune placement is one reading.** Players finger the same passage differently, for tone or for what comes next. The page aims for few shifts, not for any one player's habits.
- **Suggested chords are suggestions.** They are worked out from the melody notes in each half bar and use only the key signature's major and minor chords, so a minor tune's major V is never suggested. Chord symbols in the ABC override them.
- **One tune at a time.** Pasting replaces the current tune. Keep your ABC somewhere else.
- **The sound is synthesized.** It is close enough to check notes and shapes by ear, but it is not a recorded tenor guitar.
- **No listening.** The page does not hear the player.
- **Four strings.** A tuning changes the pitch of each string, not the number of strings.
- **Phones.** The neck needs about 900 pixels of width, so on a phone or a tablet held upright it scrolls sideways. It is designed for tablets held sideways and larger screens.

## Technical notes

- Everything is in a single `index.html`: inline CSS and JavaScript, with no build step and no libraries.
- The music logic sits in its own script block, `<script id="core">`. It never touches the page, so it can be loaded and tested on its own, for instance in Node.
- The tuning is the array `TUNE`, in MIDI note numbers (`[48, 55, 62, 69]` for C G D A), at the top of that block. It is filled in place from the settings, so every part of the page follows it. The reference card, the interval drill and the choice of string pairs for harmonized double stops are worked out from the actual distance between each pair of strings.
- Left-handed drawing renders the neck right-handed inside a mirrored SVG group and flips each label back in place, so nothing else needs to know about it.
- Notes are spelled from the key. Chord tones are spelled by letter from the chord's root, so a diminished seventh reads `G♯ B D F` and not `G♯ B D E♯`.
- The shape search tries every combination of open, fretted and muted strings and filters it by the rules above. It takes about 15 milliseconds.
- Fret spacing on the drawing mixes true equal-tempered spacing with even spacing, so high frets stay wide enough to tap.
- The ABC reader, the placement search and the double-stop rule are in the same core block. Tune placement is a dynamic-programming search whose state is a note's string and the hand position. Loading a tune, placing it and finding its double stops takes a few milliseconds.
- Each view has its own address (`#name-it`, `#chords`, `#double-stops`, `#scales`, `#tune`, `#drill`).
- The key, the settings (tuning and handedness included) and the current tune's ABC are kept in `localStorage`. Drill scores are not kept. The page works the same without storage.

## License

MIT. See [LICENSE](LICENSE).
