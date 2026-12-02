# heartmula

Sets up and runs HeartMuLa, an open-source music model that generates a full song (MP3) from lyrics plus style tags, as a local alternative to Suno. The skill covers install, the dependency fixes and source patches it currently needs, checkpoint downloads and the generation command.

## Example prompts

- "Generate a two-minute upbeat synth-pop song with female vocals from the lyrics in `lyrics.txt` using HeartMuLa."
- "Install HeartMuLa on my Linux box. I have a single 8 GB GPU."
- "Write lyrics with verse, chorus and bridge for a slow piano wedding song, then render it with HeartMuLa."

## Example output

The result is an audio file, so there is nothing to show as an image. Running it needs an NVIDIA GPU with about 8 GB of VRAM and several GB of model checkpoints.

```
$ cat assets/tags.txt
synth-pop,upbeat,female-vocal,synthesizer,drums

$ head -6 assets/lyrics.txt
[Intro]

[Verse]
City lights are waking up tonight
...

$ python ./examples/run_music_generation.py \
    --model_path=./ckpt --version="3B" \
    --lyrics="./assets/lyrics.txt" --tags="./assets/tags.txt" \
    --save_path="./assets/output.mp3" \
    --max_audio_length_ms 120000 --lazy_load true
...
CUDA memory before unloading: 6.20 GB
...
Saved: ./assets/output.mp3   (MP3, 48 kHz stereo, about 2 minutes to generate)
```

*Illustrative sample, not a recorded run.*
