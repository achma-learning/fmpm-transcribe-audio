# FMPM Transcribe Audio — AI Context File
_Last synced: 2026-12-24 @ 3910b2b_

## 1. What This Is (Plain English)
- **In one sentence:** a backup library of 1,071 medical school lectures turned into text, with a wiki that sorts them by the official S1–S10 programme and a searchable web page.
- **Why it exists:** the lectures (FMPM, the medical school in Marrakech) are long videos you can't search or paste into an AI. They were run through TurboScribe on a one-month paid plan, then everything was downloaded in case their server deletes the files (`docs/original-notes.md`).
- **Who uses it:** the owner, plus anyone with the link. The repo and the site are both public, so anything pushed is visible to everyone.
- **Vibe:** scrappy personal project with a big, valuable pile of data. The scripts are small helpers. The data is the point.

## 2. How To Run It
There is nothing to install or build just to use it.

- **Read the transcripts:** open `wiki/README.md` on GitHub, or the site: https://achma-learning.github.io/fmpm-transcribe-audio/
- **See the site locally:** open `index.html` in a browser. It is one file with no dependencies.
- **Rebuild the wiki** after adding data: `python scripts/build_wiki.py`
- **Make new transcripts yourself** (paid OpenAI key needed, plus ffmpeg installed):
  1. Setup once: `pip install openai pydub` and, on Python 3.13 or newer, also `pip install audioop-lts`
  2. Videos to MP3: `python scripts/convert/convert_vid2mp3_mono.py`
  3. Choose key and folders: `python scripts/transcribe/transcribe_launcher.py`
  4. Transcribe: `python scripts/transcribe/transcribe_all.py`
- **Free alternative:** Whisper on Google Colab, see `docs/whisper-colab-free.md`.
- **Build / deploy:** no build and no CI file in the repo. GitHub Pages serves it. _Not yet figured out:_ the exact Pages settings (branch and folder).
- **Required env vars:** none. There is no `.env.example`.

## 3. Tech Stack
- **What kind of project:** data archive + static web page + Python helper scripts + two browser userscripts.
- **Python 3:** no version pinned, no `requirements.txt`. Libraries: `openai`, `pydub`, `tkinter` (ships with Python on Windows). `build_wiki.py` and the converters use only the standard library.
- **ffmpeg:** needed by the converters and by `pydub`.
- **JavaScript:** plain, no packages. The userscripts run in Tampermonkey or similar.
- **External services:** TurboScribe (made every transcript here, hosts the share links), OpenAI API model `whisper-1` (Python scripts only), GitHub Pages.

## 4. Code Map (The Important Files Only)
- `wiki/README.md` — **open this first.** Generated, with known gaps at the bottom. Two ways in:
  - `wiki/programme/S1.md` to `S10.md`: the 1,310 official lessons, each linked to its transcripts. 880 are covered. S1 and S10 have no recordings.
  - `wiki/S7-pediatrie/` and 54 folders like it: one page per lecture with its full text and links to its files.
- `curriculum/programme-S1-S10.txt` — the official FMPM programme (semester > module > sub-module > lesson). Keep the titles exactly as they are.
- `curriculum/recording-to-lesson.tsv` — which official lessons each recording covers, checked by hand. **Fix a wrong match here**, then rebuild. An empty third column means a revision session, a practical or an off-programme topic (123 recordings).
- `index.html` — the public site: search box and TurboScribe links. Also generated, by a userscript.
- `DATA/file data/` — 12,852 files: 1,071 lectures × 6 formats (txt, pdf, docx, srt, vtt, csv) × 2 versions.
- `DATA/zip export folder/` — the 110 original zips. Same contents as `file data/`, checked file by file.
- `scripts/build_wiki.py` — builds `wiki/` from `DATA/`, `curriculum/` and the newest JSON in `link-exports/`, in about 2 seconds. Readable module titles are in `TITLES` at the top.
- `scripts/convert/convert_vid2mp3_mono.py` — video to 32 kbps mono MP3. Use this one. `convert_video2mp3.py` is the older version with bigger, higher-quality files.
- `scripts/transcribe/transcribe_launcher.py` + `transcribe_all.py` — the pair to use. The first saves settings, the second does the work.
- `scripts/transcribe/transcribe_gui.py` — older all-in-one window. The API key has to be typed into the file.
- `userscripts/turboscribe-bulk-export.user.js` — downloads every TurboScribe folder as zips, twice (with and without timestamps). This produced `DATA/`.
- `userscripts/turboscribe-share-links.user.js` — collects every share link and outputs `.txt`, `.json` and `.html`. The `.html` becomes `index.html`.
- `link-exports/` — dated outputs of that userscript. Newest is `2026-04-06/`.
- `docs/original-notes.md` — the owner's first README, kept word for word: ideas, plans, links.
- `docs/video-sources.md`, `docs/playlist-fmpm.pdf` — where the lecture videos come from.

### How data gets in
1. Lecture videos → MP3 → uploaded to TurboScribe.
2. Bulk-export userscript → zips into `DATA/zip export folder/`, unzipped into `DATA/file data/`.
3. Share-links userscript → files into `link-exports/<date>/`, and the `.html` copied over `index.html`.
4. For new lectures, add a line to `curriculum/recording-to-lesson.tsv`, tab-separated.
5. `python scripts/build_wiki.py`.

## 5. Rules For Editing This Code
- **Never commit an API key.** The repo is public. `.transcribe_config` holds the key in plain text and is in `.gitignore`: keep it there.
- **The wiki lives on GitHub, not on the site.** Don't link to `wiki/` pages from `index.html` with relative links.
- **`index.html` stays at the root with that name**, or the site breaks.
- **Don't hand-edit `index.html` or anything in `wiki/`.** Both get overwritten. Change `generateHtml` in the share-links userscript, or `scripts/build_wiki.py`. The build only deletes pages that start with its "Generated by" line, so a page you write yourself in `wiki/` survives.
- **Don't rename things inside `DATA/`** without rebuilding the wiki. Public links to those files would break too.
- **Transcripts are raw machine output.** Don't "correct" them in `DATA/`, and don't correct the copies in `wiki/` (they get overwritten). Put cleaned or AI-structured versions somewhere else.
- **Lecture language is French**, hardcoded as `language="fr"` (`scripts/transcribe/transcribe_all.py:65`). File names have accents, so always read and write UTF-8.
- **Keep `build_wiki.py` dependency-free** so it runs on any Python 3.

## 6. Fragile Bits & Landmines

**Data**
- **The `(2)` / `(3)` in folder names mean nothing.** They are the browser's download counter. In every current pair the lower number has timestamps and the higher one is clean text. `build_wiki.py` checks the contents and ignores the numbers.
- **One transcript is empty:** `S5-anapath1`, lecture 10 (*introduction à la pathologie tumorale*). The original export was empty too, so it has to be transcribed again.
- **The site misses 5 lectures** that are in `DATA/`: 1 in Sémiologie I, 4 in Sémiologie II. Both folders stop at exactly 50 links, so the share-links userscript most likely never gets past TurboScribe's first 50 rows (`scrollToLoadAll`, line 122).
- **A dash in `wiki/programme/` means "no recording matched"**, not proof the topic is never mentioned. Matching went by title, plus a look inside the transcript when the title was unclear.
- **`S8-mpr-PLAYLIST`** shows on the site with 0 transcripts and has no data here.
- **Keep `wiki` excluded in `_config.yml`.** With it included, the GitHub Pages build would likely pass its 10-minute limit and the site would stop updating (link rewriting scans every file for every link). With it excluded, a test build took 4 seconds. The wiki is read on GitHub.
- **Size:** the published site is about 885 MB, and GitHub Pages has a 1 GB limit, so there is little room left. The zips are 293 MB of that. They are duplicates, but the owner's notes say to keep them here, so ask before removing any.

**Python scripts**
- **Python 3.13+ breaks `pydub`** with `No module named 'pyaudioop'`. Fix: `pip install audioop-lts`.
- **"Update API key in transcribe script? Yes" never works.** The launcher looks for lowercase `api_key` (`transcribe_launcher.py:253`), but the script says `API_KEY`. Leave it broken: if it worked, it would write the key into a tracked file in a public repo. Answer "No"; the key still gets through via `.transcribe_config`.
- **No resume.** `transcribe_all.py` stops at the first error, and running it again redoes, and re-pays for, every file. `transcribe_gui.py` skips errors but also starts over.
- **One run at a time per folder.** Both transcribers write `temp_chunk_0.mp3` etc. into the current folder, so parallel runs overwrite each other.
- **`.MP4` in capitals is skipped on Linux**, despite the comment in `convert_vid2mp3_mono.py:75`.

**Userscripts** (they click through TurboScribe's page, so a redesign there breaks them)
- **Hard-won fix, don't simplify:** `clickDownload` in the bulk exporter blocks a form submit (line 283). TurboScribe's Download button sits inside the upload form, and a plain click submits the wrong one.
- **One action per page load** is on purpose. Progress lives in `localStorage` so a reload or crash resumes instead of restarting.
- The three-dot menu is found by the shape of its icon (`M6 10a2`, bulk exporter line 107).
- On an error the bulk exporter reloads and retries forever. Press Stop to end it.

**Skip on cleanup passes**
- `link-exports/2026-03-28/`: old, and all its links are in the newer export, but kept as history.
- Lecture file names with odd numbering or typos: they match TurboScribe's names, and the wiki uses them to find the online link.

**Open question**
- `LICENSE` is MIT, which is written for code. _Not yet figured out:_ what terms apply to the lecture content itself.

## 7. Current State
- **Last shipped:** December 2026, files sorted into `scripts/`, `userscripts/`, `docs/`, `link-exports/`; wiki added and organised by the official programme; this file and the README written; `CLAUDE.md` added, which only points here. Before that, April 2026: full TurboScribe export and site refresh.
- **Working on now:** _Not yet figured out_
- **Next up:**
  1. Redo the empty `S5-anapath1` lecture 10.
  2. Get the 5 missing links onto the site.
  3. From the owner's notes: turn raw transcripts into structured course notes with AI.

## 8. Update Protocol (Verbatim)
> **For the AI Assistant:** When asked to "Update CONTEXT.md":
> 1. Re-run Phase 0 — check for new or changed `CLAUDE.md` / `AGENTS.md` / `GEMINI.md` / `.github/` files, merge what's new, and re-run Phase 3 so each of them still points to `CONTEXT.md`.
> 2. Re-scan the tree, manifests, and `.github/workflows/` for drift.
> 3. Read our recent conversation for new decisions, fragile bits discovered, or shifted goals.
> 4. Refresh the `_Last synced_` line with today's date and current commit SHA.
> 5. Rewrite — do not append. One clean source of truth. Preserve still-true content, revise the rest.
> 6. Keep §1 and §2 in plain English. Keep the file under ~200 lines.
