# Four decks on the Traktor MX2

An unofficial control guide for mixing on A/B while keeping C/D available for loops, vocals and additional tracks. The diagram describes a custom layout for Traktor Pro 4.6.0 on Windows. The stock MX2 behaves differently.

**Documentation only.** This repository contains the guide and original illustrations. It includes no Traktor QML, installers or mod downloads. Native Instruments has not endorsed this project.

[Open the full-size PNG](MX2-Quick-Reference.png) · [Open the scalable SVG](mx2-four-deck.svg)

![MX2 four-deck quick reference showing REV, FLX, TT, JOG, FX banks, SHIFT functions and LED states](MX2-Quick-Reference.png)

## What changes when you press REV?

Left REV switches A/C. Right REV switches B/D. Blue means the main deck and orange means the secondary deck. Transport, browsing, jog wheels, pads, gain, EQ, mixer cue and meters follow the selection.

| Always within reach | Left | Right |
| --- | --- | --- |
| Channel fader and Mixer FX | A | B |
| Six-segment time remaining | A | B |
| FLX indicator | C | D |
| TT play/pause | C | D |
| JOG headphone cue | C | D |
| Top FX bank | C and FX unit 1 | D and FX unit 2 |

The FLX **button** still toggles Flux on the selected deck. Its **light** follows C/D. Hold SHIFT and press TT or JOG to select the wheel mode on the selected deck.

## Reading the lights

Blue means playing. Each lit blue strip segment represents up to one sixth of the track remaining. An active playing loop turns the whole strip green and takes priority over a flashing red end warning. Pausing turns the playback indicators off. TT is green during playback and JOG is yellow when headphone cue is on.

## Top FX banks

Count from the dry/wet knob on each side. Hold SHIFT on that same side to access the unit parameters and their native button feedback.

| Pair | Knob | Button | With SHIFT |
| --- | --- | --- | --- |
| 1 | Dry/wet | Unit on/off | Unchanged |
| 2 | Low EQ | Bass kill, red when killed | FX parameter and button 1 |
| 3 | Mixer FX amount | Mixer FX on/off, lit in the effect color | FX parameter and button 2 |
| 4 | Volume | Loop on/off, green when active | FX parameter and button 3 |

Double-tap button 4 without SHIFT to start or resize an eight-beat loop. Knobs 2–4 use soft takeover. After switching layers, move the knob through the current software value to pick it up.

## Feedback

[Open an issue](https://github.com/cataliz3er/mx2-4deck-mod/issues) with suggestions about the controls, indicators or diagram. Please keep contributions to documentation and original illustrations. See the [Native Instruments EULA](https://www.native-instruments.com/en/company/legal-information/end-user-license-agreement/) for the vendor’s software terms.
