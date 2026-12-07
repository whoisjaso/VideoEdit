# Pronunciation and heteronym check (voice standard)

Applies to every voiceover made from this repo.

## Pronunciation and heteronym check

Standing rule from the owner (2026-12-07) for every voiceover, in every repo, with every engine. Nothing ships with a mispronunciation.

**Why this exists.** The pre-sleep video was delivered saying "unable to truly live their lives" with the first "live" rhyming with
"five" (as in a live show). It is the verb and rhymes with "give". The engine guessed, nobody checked, and the owner caught it by ear.
That mistake is the first row of the pronunciation dictionary.

**Before any TTS render**
1. Scan the script for heteronyms, words spelled the same and said differently by meaning: live, lives, read, lead, close, tear, wind,
   wound, record, present, minute, use, bow, desert, object, content, refuse, project, produce, permit, separate, estimate, and the
   others in the tool's list (does, house, excuse, contract, conduct, increase, address, perfect, subject, graduate, resume, polish...).
   Run `python3 tools/pronunciation_check.py <script>`. It exits 1 while any flagged word is unresolved.
2. Resolve each one from its sentence, then force the right sound with the engine's own control:
   - **Kokoro** (misaki G2P): inline phonemes, `[live](/lˈɪv/)`. With `kokoro-onnx`, phonemize the whole line, swap in that word's
     phonemes and pass `is_phonemes=True`.
   - **ElevenLabs**: a pronunciation dictionary or phoneme tags on the models that support them. On models that ignore them (v3),
     respell the word in the text sent to the engine ("liv", "cloze", "red") and keep the real spelling in the script and on screen.
   - Any other engine: its phoneme, SSML or respelling control. If it has none, respell.
   If the engine's default is already right for that sentence, record that you checked it (the tool tells you where).
3. Brand names and odd words go through the same gate. "olaceo" is said "oh-LAH C-E-O", never "oh-lay-see-oh".

**The dictionary.** `docs/pronunciation.csv` holds one row per word and meaning: word, context, meaning, IPA, engine syntax (Kokoro, respelling),
date found, note. Add a row every time a mistake is found, by anyone, in any repo. Never delete rows.

**After the render**
1. Transcribe the audio with word timestamps (Whisper or faster-whisper).
2. Find every flagged word and check that exact moment. Run the tool again with `--timings` and `--clips` to cut a short clip of each.
   A transcript alone proves nothing here: Whisper writes "live" for both sounds.
3. A person listens to each clip. An agent that cannot hear must do both of these and say so in the delivery note: confirm the phonemes
   the engine was given for that word, and compare the clip against the same voice saying a rhyme pair (give / five, doze / dose).
   Then hand the clip list to the owner.
4. Any wrong word is re-rendered before delivery. Patch only that line, keep its length (pad it, or take the difference out of the
   pause after it) so the cut does not move, and keep room tone and music running through the patch.
