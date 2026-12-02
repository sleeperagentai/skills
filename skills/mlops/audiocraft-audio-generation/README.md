# audiocraft-audio-generation

A guide to Meta's AudioCraft library: MusicGen for text-to-music (with optional melody conditioning and stereo), AudioGen for sound effects, and EnCodec for audio compression. Reach for it when you want a script that turns a text description into a WAV file.

## Example prompts

- "Write a script that uses MusicGen small to generate three 10-second lo-fi hip hop loops and saves them as loudness-normalised WAV files."
- "I have `hum.wav` with a melody I recorded. Use musicgen-melody to turn it into an orchestral version, 20 seconds long."
- "Generate a 5-second sound effect of rain on a tin roof with AudioGen, and tell me how much VRAM I need."

## Example output

```python
# generate_lofi.py
from audiocraft.models import MusicGen
from audiocraft.data.audio import audio_write

model = MusicGen.get_pretrained('facebook/musicgen-small')
model.set_generation_params(
    duration=10,      # seconds
    top_k=250,
    temperature=1.0,
    cfg_coef=3.0,     # text adherence
)

descriptions = [
    "chill lo-fi hip hop beat with jazzy piano",
    "lo-fi hip hop with vinyl crackle and mellow guitar",
    "slow lo-fi beat with warm bass and soft rhodes chords",
]
wav = model.generate(descriptions)   # (batch, channels, samples)

for i, audio in enumerate(wav):
    audio_write(f"lofi_{i}", audio.cpu(), model.sample_rate,
                strategy="loudness", loudness_compressor=True)
```

```
$ python generate_lofi.py
$ ls *.wav
lofi_0.wav  lofi_1.wav  lofi_2.wav      # 32 kHz mono, 10 s each
```

*Illustrative sample, not a recorded run.*

The output of this skill is audio, so there is nothing to show as an image. Running it needs PyTorch, the AudioCraft package and a model download of several gigabytes.
