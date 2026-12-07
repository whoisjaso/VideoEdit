# CLAUDE.md

Read `README.md` first.

## Pronunciation and heteronym check (every voiceover, owner rule 2026-12-07)
Full rule: `docs/pronunciation-check.md` ("Pronunciation and heteronym check"). Tool: `tools/pronunciation_check.py`. Dictionary: `docs/pronunciation.csv`.
- **Before any TTS render**, scan the script for heteronyms (spelled the same, said differently by meaning): live, lives, read, lead, close,
  tear, wind, wound, record, present, minute, use, bow, desert, object, content, refuse, project, produce, permit, separate, estimate and
  the rest of the tool's list. Resolve each from context and force the right sound with the engine's phoneme or respelling control
  (Kokoro: `[live](/lˈɪv/)`; ElevenLabs: pronunciation dictionary, phoneme tags or respelling, "liv").
- **Keep the dictionary** (word, context, IPA, engine syntax) and add a row every time a mistake is found. "olaceo" = "oh-LAH C-E-O".
- **After the render**, transcribe with word timestamps (Whisper), find every flagged word and listen-check those exact moments
  (`tools/pronunciation_check.py <script> --timings ... --clips ...`). Any wrong one is re-rendered before delivery. Nothing ships with a mispronunciation.
- **First entry, why the rule exists:** the pre-sleep video shipped "unable to truly live their lives" with "live" rhyming with "five".
  It is the verb and rhymes with "give".
