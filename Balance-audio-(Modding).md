## Docker
See https://github.com/Inventorum-Development-Team/tools-normalizer

### Normalize all `.wav` files to to -9 dBFS
`find -iname '*.wav' -print -exec ffmpeg-normalize -f {} --normalization-type peak --target-level -9 --output {} \;`

### Normalize all `.ogg` files to to -9 dBFS
`find -iname '*.ogg' -print -exec ffmpeg-normalize {} -c:a pcm_s16le --normalization-type peak --target-level -9 --output {}.wav \;`

### Downmix all `.wav` files stereo to mono
`find -iname '*.wav' -print -exec ffmpeg -i {} -ac 1 {}-mono.wav \;`

### Encode `.wav` files back to `.ogg`
`find -name '*.wav' -exec ffmpeg -i {} -acodec libvorbis {}.ogg \;`

### Batch rename bad suffixes (i.e. .ogg.wav => .wav)
`find . -name "*.ogg.wav" -exec rename -v 's/\.ogg\.wav$/\.wav/i' {} \;`

### Batch rename bad suffixes (.ogg.wav-mono.wav.ogg => .ogg), overwrite original
`find . -name "*.ogg.wav-mono.wav.ogg" -exec rename -f -v 's/\.ogg\.wav-mono\.wav\.ogg$/\.ogg/i' {} \;`