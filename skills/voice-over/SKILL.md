---
name: voice-over
description: Generate natural sounding voice.
---

## Direct the read

If the user hasn't described the narration style, ask "How do you want the narration to sound?" Pass their description to `--instructions` for each take.

## Record in passages

Use Qwen3-TTS 1.7B CustomVoice with the requested voice and language. For installation, voice names, device selection, and the synthesis command, see [setup](references/setup.md).

Group the script into passages of 2-4 connected sentences, aiming for about 15 seconds per take. Keep a thought and its payoff together. Pass the whole passage in one text argument so the model can phrase the sentences together.

Give each passage a distinct seed. Save each raw WAV with its passage number and seed, such as `take-03-seed-103.wav`. If a reading sounds stiff or a word is wrong, generate that passage again with a fresh seed and a new filename. Assemble from the selected WAVs.

## Check what was said

Before transcribing, list the passage's unusual terms: names, acronyms, product names, and coined words, such as "Crumb", "AMI", "SYN" and "ACK". Pass only that list to the recognizer as its hotwords, never the whole passage, so it can still hear a word that was read wrong. A recognizer that hasn't been told the terms mishears correct readings ("Crumb" as "Chrome") and makes good takes look wrong.

Transcribe each selected WAV with a speech recognizer for the narration language. Compare the transcript with the passage. Treat "3,000" and "three thousand" as equivalent. Flag changed values, units, names, and missing words. On a mismatch such as "three thousand" versus "thirty thousand," replay the flagged phrase against the script. Keep the take if the words are clear and correct. Regenerate and recheck the passage if the reading is wrong or ambiguous.

## Finish the audio

Join the selected WAVs in script order. Start the track with 1.0 second of silence before the first word: Bluetooth earbuds and some players lose the first moments of audio while they wake up. Leave 0.2-0.6 seconds of silence between passages, counting silence already present at the edges. Use the shorter pause for a continuing thought and the longer pause for a change of subject. Run FFmpeg once on the joined track to reduce low-frequency rumble, normalize loudness across the narration, and export the AAC file. Keep `-aac_coder fast`: with the default coder, some FFmpeg builds (seen on 9.1 for Windows) stall at the end of the opening silence and never finish.

```sh
ffmpeg -i joined.wav -af "highpass=f=45,loudnorm=I=-16:TP=-1.5:LRA=9" -c:a aac -aac_coder fast -b:a 192k -ar 48000 narration.m4a
```
