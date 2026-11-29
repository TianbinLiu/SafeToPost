# Narration voice — research and settings

The first cut used Windows SAPI (`Microsoft David Desktop`). It is a concatenative/formant voice:
intelligible, but flat and mechanical. The fix is a **neural TTS voice** plus a small amount of
post-processing, not a lot of pitch-shifting.

## Options surveyed

| Option | Quality | Offline | Cost / licence | Notes |
|---|---|---|---|---|
| **edge-tts** (Microsoft Edge neural voices) | Very good, conversational | No (online) | Free, unofficial client | Same voices as Edge Read Aloud; `--voice`, `--rate`, `--pitch`, `--volume`. Voices: `en-US-BrianNeural` (casual), `en-US-AndrewNeural` (warm), `en-US-ChristopherNeural` (authority), `en-US-GuyNeural` (energetic). [GitHub](https://github.com/rany2/edge-tts) |
| **Kokoro-82M** | Very good, lightweight | Yes | Apache-2.0 | 82M params, 24 kHz; male voices `am_michael`, `am_adam`, `am_onyx`; needs PyTorch + `espeak-ng`. [GitHub](https://github.com/hexgrad/kokoro) |
| **Piper** | Good, fast | Yes | MIT / voice-dependent | VITS voices; `en_US-ryan-high` is a strong male narrator. [GitHub](https://github.com/rhasspy/piper) |
| **RVC / Ultimate-RVC** | Timbre cloning | Yes | Open, GPU recommended | Converts any TTS into a target timbre; overkill for a 64-second course demo. [GitHub](https://github.com/howardchung/ultimate-rvc) |
| Azure Speech / ElevenLabs | Best | No | Paid API key | SSML styles and prosody; not needed for this project. |

## What makes a male TTS voice sound human

1. **Neural model first.** No amount of EQ rescues a formant voice.
2. **Small parameter moves.** Rate −3 % to −8 %; pitch −1 Hz to −3 Hz. Beyond ±4 Hz it sounds
   processed. Do not pitch-shift and time-stretch separately unless you use a formant-preserving
   tool (`rubberband`).
3. **Punctuation is prosody.** Short sentences, commas, periods. Edge-TTS turns them into pauses
   and falling/rising intonation. Avoid one long run-on sentence.
4. **Light mastering** (this is the “timbre” part):
   - high-pass at 80 Hz — remove rumble
   - +1.5 dB at 180 Hz — chest/warmth
   - +1 dB at 3.4 kHz — presence/consonants
   - de-esser at 5–8 kHz
   - compressor 2.5:1, −18 dB threshold — even level
   - loudness −16 LUFS (streaming) or −14 LUFS (loud room)
5. **Do not add reverb** for a screen demo; it reads as “phone call”.
6. **Room tone is fine.** A completely silent track sounds synthetic; a −60 dB noise floor or very
   short room reverb can help, but it is optional.

## Final choice for this video\n\n**`en-US-BrianNeural`, rate −5 %, pitch −2 Hz**, with the EQ/compression chain below. The v2 render is 60 seconds.\n\n## Recommended pipeline for this video

- Voice: `en-US-BrianNeural` (casual, approachable) or `en-US-AndrewNeural` (warm, confident)
- `--rate=-5% --pitch=-2Hz`
- Post: high-pass 80 Hz → EQ 180 Hz +1.5 dB → EQ 3.4 kHz +1.2 dB → de-esser →
  compressor 2.5:1 → loudnorm −16 LUFS
- 24 kHz mono from edge-tts → 44.1 kHz stereo for the MP4

## Reproduce

```bash
pip install edge-tts

edge-tts --voice en-US-BrianNeural --rate=-5% --pitch=-2Hz \
  --text "This is Safe to Post, a real demo running on Android." \
  --write-media line.mp3

ffmpeg -i line.mp3 -af "\
highpass=f=80,\
equalizer=f=180:t=q:w=1:g=1.5,\
equalizer=f=3400:t=q:w=1.2:g=1.2,\
deesser,\
acompressor=threshold=-18dB:ratio=2.5:attack=8:release=120,\
loudnorm=I=-16:TP=-1.5" \
-ar 44100 -ac 2 -b:a 192k line.wav
```

The comparison page used to pick the voice is `voice_compare.html` in the course folder
(served at `http://127.0.0.1:8765/voice_compare.html` while the local server is running).
