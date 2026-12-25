# Reel SFX and editing breakdown: @conversion.doc and @cryothum

Sources: 13 reels from @conversion.doc (the viral DEFlhsdoLFv plus the 12 most recent) and 1 reel from @cryothum (Dgkm4MutE3T).
Method: I separated the voice from the background (Demucs), detected each SFX hit above the music bed, clustered the hits by sound, and analysed frames for edit rhythm and style.

---

## 1. @conversion.doc

### Format mix (13 reels)
| Format | Reels | Audio |
|---|---|---|
| Minimal black-and-white motion graphics | 11 (incl. the 4.5M-view one) | Voiceover + SFX, **no music** |
| Selfie talking head (walking, outdoors) | 2 (DduLC0zoOOp, DdpI00IoeIj) | Voice only, no music, no SFX |

The motion-graphics format is the one that performs; the talking-head reels have no sound design at all.

### Sound design rules (measured)
- **No music bed.** The background measures about -50 dB, which is silence. The voice sits around -20 dB.
  - The viral reel (DEFlhsdoLFv) is the exception: it has a quiet bed at about -36 dB, roughly 15 dB under the voice.
- **SFX density:** about 7–8 hits per 10 seconds, so one sound every 1.3s on average.
- **SFX volume:** short and quiet. The hits sit underneath the voice and never compete with it.
- **Sync:** about half the hits land within 0.2s of an on-screen motion, with a median offset of +3 ms (frame-accurate). The rest sit under smaller animations the motion detector didn't catch.

### Their SFX kit: 8 recurring sounds (clips in `conversion.doc_sfx/`)
The "what it's used for" column comes from the frames around each hit (see the screenshots below).

| # | Sound | Hits | Reels using it | What's on screen when it plays |
|---|---|---|---|---|
| 01 | **Soft swish**: fast-attack airy burst, about 0.2s | 82 | 11/11 | An icon **morphs into the next icon**, or a curved line sweeps across |
| 02 | **Tiny click / tick**: very short, bright | 75 | 11/11 | An icon **changes state**: circles flip to $ coins, a slash strikes through, a detail draws on |
| 03 | **Whoosh**: swells in and out, about 0.5s | 26 | 10/11 | A **group rearranges or collapses** into the next idea (orbit spins, row of items shrinks into one badge) |
| 04 | **Pop-pop sequence** (double transient) | 24 | 7/11 | **Several small items pop in one after another**: dots drop in, Q1–Q4 tiles, people icons stack |
| 05 | **Rising blip / bloop**: tonal, pitch glides up | 18 | 8/11 | A **positive icon lands**: heart → lightbulb, checkmark, bar chart growing, building appears |
| 06 | **Ding / chime**: tonal, sustained | 17 | 8/11 | A **transformation reveal**: shapes merge into one, box → eye, square → person |
| 07 | **Sparkle / shimmer** | 17 | 7/11 | **Money / value** moments: $ signs appear, coins glow |
| 08 | **Tick train** (about 10 ticks/s) | 10 | 3/11 | **Numbers counting up** ($78,684 → $152,754, 71× → 100×) or a scribble drawing on |

**Screenshots of each sound in context.** Each sheet shows 4 examples from different reels, with frames at -0.2s / **hit** / +0.15s / +0.35s / +0.6s:

| Sound | Screenshots |
|---|---|
| 01 Soft swish | `frames/sfx_in_context/01_soft-swish_pop-in.jpg` |
| 02 Tiny click | `frames/sfx_in_context/02_tiny-click_tick.jpg` |
| 03 Whoosh | `frames/sfx_in_context/03_whoosh_transition.jpg` |
| 04 Pop-pop | `frames/sfx_in_context/04_pop-pop_sequence.jpg` |
| 05 Rising blip | `frames/sfx_in_context/05_rising-blip_bloop.jpg` |
| 06 Ding | `frames/sfx_in_context/06_ding_chime.jpg` |
| 07 Sparkle | `frames/sfx_in_context/07_sparkle_shimmer.jpg` |
| 08 Tick train | `frames/sfx_in_context/08_tick-train_typing.jpg` |

The same sheet is also saved inside each sound's folder as `SCREENSHOTS_<type>.jpg`.

Sounds 01 and 02 make up 157 of 269 hits (58%). The whole style is built on a **soft swish for "something appears"** and a **tiny click for "something changes"**, with the other six as accents.

### Editing style
- **Canvas:** pure black (#000), pure white strokes, zero colour.
- **Illustrations:** thin white line icons (outline style) with a soft **outer glow / bloom** on key elements.
- **Layout:** one centred icon or diagram per beat in the middle of the frame, with lots of negative space.
- **Captions:** small white bold geometric sans (Montserrat-like) in sentence case, placed **top third**, 2–5 words per card, no box or background.
- **Pace:** the caption changes every **~0.9s** (0.75s on the viral reel) and the illustration changes every **~1.2–1.6s**.
- **No hard cuts.** Everything is one continuous animated canvas: elements draw on, morph, orbit, scale and glow, then fade out.
- **Motion vocabulary:**
  - Circles orbiting a central circle (= "you" vs. customers)
  - Rings expanding or drawing on
  - Particle bursts
  - Spotlight cones
  - Icons swapping state (✓, ✗, crossed-out diamond)
  - A mouse cursor clicking UI mock-ups
- **Script:** an attack hook ("Customers don't care about you."), a run of 3 parallel beats, a reframe, the fix, then a soft-loop ending ("Remember,…") that drives rewatches. The reels run 22–46s.

---

## 2. @cryothum (Dgkm4MutE3T, 75s)

### Sound design
- **Continuous music bed:** about 112 BPM, mostly tonal (harmonic-to-percussive ratio about 8:1), mixed **loud**, only about 6 dB under the voice.
- **Music swell at the story turn:** the bed jumps about +8 dB at **~35s**, right where the script moves to the comparison ("Imagine two people…"), and stays up through the payoff.
- **Screenshots:** `frames/sfx_in_context/cryothum_candidates.jpg` shows 6 examples. The hits land on:
  - the BUY click, while the net-worth counter races up
  - a new scene sliding in (machine, iceberg, countdown)
  - a counter ticking (6M → 3M, 24 → 68)
- **SFX are buried in the mix:** I found 52 off-beat transients synced to on-screen motion (in `cryothum_sfx/`). These are likely pops, clicks and whooshes on UI elements. Confidence is lower than for @conversion.doc because the music masks them.
- I also included the full background with the voice removed (`_FULL_background_no_voice.wav`) and the percussive layer on its own.

### Editing style
- **Canvas:** near-black with a faint **dot grid**, plus a **vignette / spotlight** from the top centre.
- **Characters:** glowing white **stick-figure "everyman"** characters standing on a dashed ground line, like a side-scrolling stage.
- **Captions:** a white **pill label** at the top with small uppercase text, used as a chapter title per beat rather than word-by-word subs.
- **UI props:**
  - Big counters (net worth "$3,509 → $1,017,515", "5 MONTHS" ring timer)
  - Browser and app cards, progress bars
  - Bar-chart comparisons (36 vs 0, 140 vs 12)
  - An iceberg of "?" marks, a rocket launch, a hot-air balloon
  - A final exponential curve
- **Pace:** the visual changes every **~1.1s**, using continuous animated transitions rather than cuts.
- **Ending:** a big title card ("START BEFORE YOU KNOW HOW.") over the growth curve.
- **Script:** a 75s essay voiceover at about 3.5 words per second. It opens with a contrarian claim, flips the cause and effect, tells a two-person comparison story, then closes on a reframe.

---

## 3. How the two accounts differ
| | @conversion.doc | @cryothum |
|---|---|---|
| Music | None (silence + SFX) | Loud continuous bed that swells at the story turn |
| SFX role | Main sound layer, about 8 hits per 10s, clearly audible | Accents buried in the music |
| Visual | Abstract line icons with glow | Stick-figure story scenes + UI data props |
| Captions | Word-chunk subs, top third | Chapter pill labels |
| Length | 22–46s | 75s |

---

## 4. Free replacements for the main sounds (CC0, from Freesound)
Pick by ear. Each one should match the matching `BEST_EXAMPLE.wav`.
- **01 Soft swish:**
  - qubodup "Swoosh 15 Windy" 0.41s: https://freesound.org/people/qubodup/sounds/60002
  - D4XX "Swoosh 1" 0.32s: https://freesound.org/people/D4XX/sounds/607252
- **02 Tiny click:**
  - benzix2 "UI Button Click" 0.12s: https://freesound.org/people/benzix2/sounds/467951
  - TriqyStudio "SharpClick" 0.43s: https://freesound.org/people/TriqyStudio/sounds/653369
- **03 Whoosh:**
  - LloydEvans09 "whoosh" 0.73s: https://freesound.org/people/LloydEvans09/sounds/332003
  - Kinoton "Whoosh #1" 0.8s: https://freesound.org/people/Kinoton/sounds/427823
- **04 Pop-pop sequence:**
  - PacmanGamer "Mouse double clicking" 0.26s: https://freesound.org/people/PacmanGamer/sounds/209751
- **05 Blip / pop:**
  - ConarB13 "Pop Sound" 0.24s: https://freesound.org/people/ConarB13/sounds/401542
  - brandondelehoy "Hollow pop" 0.51s: https://freesound.org/people/brandondelehoy/sounds/333428
- **06 Ding:**
  - greenvwbeetle "Ding 1" 0.52s: https://freesound.org/people/greenvwbeetle/sounds/241288
  - Leonardmedia.nl "pling ui ding" 2s: https://freesound.org/people/Leonardmedia.nl/sounds/627794

## Files
- `conversion.doc_sfx/<type>/BEST_EXAMPLE.wav`: the most typical hit of each sound type.
- `conversion.doc_sfx/<type>/all_hits/`: every detected hit, named `<reel>__<n>_<time>s.wav`.
  - These are cut from the voice-removed stem, so a few may carry faint voice bleed.
- `cryothum_sfx/`: candidate SFX hits, the full voice-removed background, and the percussive layer.
- `frames/`: 1-frame-per-second contact sheets for every reel, close-ups, and SFX spectrograms.
- `frames/sfx_in_context/`: screenshots of what's on screen when each sound plays.
