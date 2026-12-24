# FMPM Transcribe Audio

> 1,071 lectures from the Marrakech medical school (FMPM), turned into text you can search, read and paste into an AI.

**Quick start:** 1. Open the [wiki](./wiki/README.md) · 2. Pick your semester and module · 3. Read the lecture, or download it as text, PDF, Word or subtitles.

![The site, searching for "insuffisance"](./docs/preview.png)

## What it is

About 700 hours of recorded lectures from S2 to S9, transcribed in French and sorted by module and matched to the official programme. It's for FMPM students who would rather search a lecture than scrub through a long video to find one sentence.

Every lecture comes in two versions: one **with timestamps**, to jump to the right moment in the video, and one as **clean text**, to read or feed to NotebookLM, Claude or Gemini. The files are stored here in the repo, so they stay available even if the transcription service deletes its copies.

These are automatic transcriptions. They get medical words wrong sometimes, so check anything important against the course.

## Install & run

To use the transcripts there is nothing to install:

1. Open the [wiki](./wiki/README.md), or search titles on the [site](https://achma-learning.github.io/fmpm-transcribe-audio/).
2. Pick your semester and module.
3. Read the lecture there, or download it as text, PDF, Word or subtitles. Whole modules come as a zip.

**Only want the scripts?** The full repo is over 1 GB, so skip the data:

```bash
git clone --filter=blob:none --sparse https://github.com/achma-learning/fmpm-transcribe-audio.git
cd fmpm-transcribe-audio
git sparse-checkout set scripts userscripts docs
```

**Transcribing your own lectures?** You need Python 3, [ffmpeg](https://ffmpeg.org/download.html) and a paid OpenAI API key:

```bash
pip install openai pydub
pip install audioop-lts    # only on Python 3.13 or newer
```

No budget? The [Google Colab guide](./docs/whisper-colab-free.md) does it for free.

## Usage

You're revising childhood asthma. Open the [S7 programme](./wiki/programme/S7.md), find *Asthme de l'enfant et du nourrisson* and click its transcript. The page has the full text, and the timestamped file starts like this:

```text
(0:00 - 0:28)
Ce cours va aborder une pathologie chronique, très fréquente, à savoir l'asthme
de l'enfant et du nourrissant. L'asthme est une maladie inflammatoire chronique
caractérisée par son polymorphisme clinique éthiologique et évolutif. [...]
```

(See "nourrissant"? That's what we mean by "check it against the course".)

To transcribe a folder of your own videos, run these in order:

```bash
python scripts/convert/convert_vid2mp3_mono.py       # videos -> small MP3s
python scripts/transcribe/transcribe_launcher.py     # paste your key, choose folders
python scripts/transcribe/transcribe_all.py          # MP3s -> one .md per lecture
```

When the launcher asks to update the key in the script, answer **No**. It works without it.

### Using TurboScribe? Two userscripts

They run in Tampermonkey or Violentmonkey, and add buttons to your TurboScribe dashboard:

- [Install: bulk export](https://github.com/achma-learning/fmpm-transcribe-audio/raw/main/userscripts/turboscribe-bulk-export.user.js) downloads every folder in all six formats, with and without timestamps. It takes some time, but it works.
- [Install: share links](https://github.com/achma-learning/fmpm-transcribe-audio/raw/main/userscripts/turboscribe-share-links.user.js) collects every share link and builds a searchable page like the one above.

## What's new

**December 2026**: the [wiki](./wiki/README.md). It lists all 1,310 official lessons from S1 to S10, 880 of them with a transcript you can read right there. S1 and S10 have no recordings yet.

## Why I built this

I wanted the lectures as text, not as hours of video. The cheapest way was to pay TurboScribe 20€ for just one month, do all the transcribing, and not forget to cancel. But then the files sit on someone else's server, so this is the backup copy in case they get deleted.

## License

MIT, see [`LICENSE`](./LICENSE).

## See also

- [`CONTEXT.md`](./CONTEXT.md): for AI assistants joining the project
- [`docs/original-notes.md`](./docs/original-notes.md): my raw notes and ideas, including the "second brain" one
- [`docs/video-sources.md`](./docs/video-sources.md): where the lecture videos come from
