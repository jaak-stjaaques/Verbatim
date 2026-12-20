# Changelog

## 0.0.1

The first VERBATIM, on Dinghy (taken from ORRERY 0.0.2's platform and pages): a TMS5100 speech chip with a word on
every key, that speaks, and sings. See [the operator manual](docs/OPERATOR-MANUAL.md).

- **The chip**: the TMS5100 as MAME emulates it, with its own tables: a chirp or a hiss through a 10-stage lattice
  filter, a frame every 25 ms, the 14-bit arithmetic and the clipped output.
- **585 words** (one word each, none twice) coded as TMS5100 frames, about 1,700 bits a second, said by SVOX Pico and
  coded by `tools/encode_words.py`.
- **Hold HOME: 27 new words** from the DECK (ALGORITHM): ALL, SENTENCE (each column of keys a sentence), SPELL,
  NUMBERS, ROBOT, CREATURES, SEA AND SKY, KITCHEN. HOME shows the words as they sit on the keys. **SELECT** changes
  the last key's word.
- **SEL: SAY IT AGAIN**; hold SEL: the other way round.
- HOME: PITCH, SPEED, VIB SPEED, VIBRATO. EDIT: THROAT, MOUTH, VOICING, BITS; EDIT again: GLITCH, STUTTER, BACKWARDS,
  BUZZ. ENV: ATTACK, RELEASE, MODE (ONE SHOT, GATE, FREEZE, LOOP), SING. OCT− / OCT+: the voice by octaves.
- **Random sentences**: the SEQ and the ARP say the words the keys have now, so HOLD HOME turns the same SEQ into a new
  sentence. Their RATE goes from 1 BAR to 1/32, dotted and triplets.
- **It sings**: ARP again goes OFF, WORDS, NOTES. In NOTES the keys of the ARP page are notes in GLO's KEY and SCALE,
  and every word is sung on the ARP's note; SING holds the vowel to fill the note, GLIDE slides between notes, the
  VIBRATO comes in on long notes.
- GLO: KEY (the keys set it), SCALE, TEMPO, SWING (the SEQ and the ARP); GLO again: MIDI CH, SYNC.
- ORRERY's FX (SPACE, REVERB, ECHO TIME, ECHO), LFO (PITCH, SPEED, THROAT, GLITCH) and motion lanes. 9 voices:
  VERBATIM, ROBOT, WHISPER, GIANT, CHIPMUNK, BROKEN TOY, CATHEDRAL, MIRROR, SINGER.
- At power-on it says its name, once.
