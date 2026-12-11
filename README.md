# Keystroke Recordings Dataset

Audio recordings of keystrokes on a mechanical keyboard, made with a phone microphone. They can be used for research on acoustic side-channel attacks on keyboards, which identify keys from their sound.

The dataset was recorded for the engineering thesis *"Identyfikacja klawiszy klawiatury komputerowej na podstawie analizy sygnału akustycznego z wykorzystaniem metod uczenia maszynowego"* (*Identification of computer keyboard keys from acoustic signal analysis using machine learning*). It follows the layout and recording procedure of the public dataset from Harrison, Toreini & Mehrnezhad (2023), [*A Practical Deep Learning-Based Acoustic Side Channel Attack on Keyboards*](https://arxiv.org/abs/2308.01074) ([JBFH-Dev/Keystroke-Datasets](https://github.com/JBFH-Dev/Keystroke-Datasets)). Code written for that dataset works on this one without changes.

## Contents

| | |
|---|---|
| Keys (classes) | 36: digits `0`–`9` and letters `a`–`z` |
| Presses per key | 25 |
| Total keystrokes | 900 |
| Files | one recording per key, named after the key (`a.wav`, `7.wav`, …) |
| Recording length | about 25–40 s per key |

```
raw/   <key>.m4a   original phone recordings (AAC, 48 kHz, mono, ~64 kb/s)   ~11 MB
wav/   <key>.wav   prepared recordings (PCM 16-bit, 48 kHz, mono)            ~112 MB
```

Use `wav/` in most cases. `raw/` holds the unmodified files as they came from the phone.

## Recording setup

![Recording setup: an iPhone on a folded green microfibre cloth to the left of the SPC Gear keyboard, with a tape measure showing the 17 cm distance](images/setup.jpg)

| Parameter | Value |
|---|---|
| Keyboard | SPC Gear GK630K Tournament |
| Switches | Kailh Blue (mechanical, clicky) |
| Recording device | iPhone 15 Pro, Voice Memos app |
| Phone placement | on a folded microfibre cloth, 17 cm from the left edge of the keyboard |
| Sample rate | 48 kHz |
| Channels | 1 |
| Format | AAC (`.m4a`), converted to WAV |

## How `wav/` was made from `raw/`

Each recording ends with the screen tap that stopped Voice Memos. That tap is loud enough for the keystroke isolation algorithm to count it as a keystroke in some files. So each file was converted to 16-bit WAV without resampling, and its last 1.5 s was cut. Every file has at least 2 s of silence after the last keystroke, so no keystroke is lost.

```bash
mkdir -p wav
for f in raw/*.m4a; do
  d=$(ffprobe -v error -show_entries format=duration -of csv=p=0 "$f")
  ffmpeg -nostdin -v error -y -i "$f" -t "$(echo "$d - 1.5" | bc)" -c:a pcm_s16le "wav/$(basename "$f" .m4a).wav"
done
```

The 25 presses are not labelled with timestamps. Find them with an onset or energy-threshold method, such as the `isolator` function in the [Keystroke-Datasets README](https://github.com/JBFH-Dev/Keystroke-Datasets).

## Results

In the thesis, a small CNN on 64×64 log-mel spectrograms reached a mean test accuracy of 98.44% on this dataset (180 test keystrokes, 70/10/20 split, mean over seeds). It reached 98.33% on the Harrison et al. phone recordings.

## License

This dataset (the recordings in `raw/` and `wav/`) is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it for any purpose, including commercial use, as long as you give appropriate credit link to the license and indicate if changes were made. See [`LICENSE`](LICENSE).
