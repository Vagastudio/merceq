<p align="center">
  <img src="assets/logo.png" width="128" alt="Merceq logo">
</p>

<h1 align="center">Merceq</h1>

<p align="center">
  <b>A fully local media library and culling app for videographers.</b><br>
  Offload, cull, search and hand off your footage. On your Mac, and only on your Mac.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-12%2B-black?logo=apple" alt="macOS 12+">
  <img src="https://img.shields.io/badge/Apple%20Silicon-M1%2B-black" alt="Apple Silicon">
  <img src="https://img.shields.io/badge/core-Rust-b7410e?logo=rust" alt="Rust">
  <img src="https://img.shields.io/badge/tests-5%2C000%2B-2ea44f" alt="5,000+ tests">
  <img src="https://img.shields.io/badge/cloud-none-555" alt="No cloud">
  <img src="https://img.shields.io/badge/languages-8-555" alt="8 languages">
</p>

<p align="center">
  <a href="https://vagastudio.io/merceq"><b>Website</b></a> ·
  <a href="HOW-WE-TEST.md"><b>How we test</b></a>
</p>

---

## Why I built it

I work behind the bar and run the social media for the same bars, and I have
for years. I film every night with two or three cameras, usually a
phone, an action camera and a main camera, and come home with hundreds of clips
spread across cards and devices. Filming is the easy part. Copying everything
safely, going through every camera's footage and finding the few seconds worth
posting takes longer than the night itself.

The tools I tried didn't fit that job. Editors are built for cutting, not for
sorting a whole shoot. Cloud services wanted my footage uploaded. Photo apps
didn't really understand video. So I built the tool I needed: one place to
bring in footage from every camera, cull it fast and hand it to the editor.

I'm not a programmer. I designed Merceq, made every product decision and tested
it on my own footage and my own Macs, building it with AI coding tools. The hard
part wasn't writing code but keeping something this large from breaking, which
is why most of the work went into testing ([How we test](HOW-WE-TEST.md)).

For the last two months I've also been using Merceq for my own work, every
week, on real shoots. Most fixes start with something that slowed me down.

## One path from card to timeline

Merceq follows a shoot from the moment the card comes out of the camera to the
moment the clips land in your editor. Each step hands its work to the next, so
nothing is copied twice, retyped or lost between apps.

```
Card  →  Offload  →  Cull  →  Review  →  Search  →  Shot list  →  Hand off
```

**1. Offload.** Plug in a card and Merceq recognizes it. Every file is copied,
read back and compared with the source, and an ASC MHL report is written, the
standard DITs use. Pull the card or shut the Mac mid-copy and the job picks up
where it left off. iPhone and Android footage comes over a cable too.

**2. Cull.** See the whole shoot in one grid. Hover a clip to scrub its real
frames. Hold or Reject from the keyboard, sort into folders with 1–9 (more below),
undo anything with ⌘Z. Put two takes side by side and pick the better one.

**3. Review.** Press Space for a large preview. 4K and HDR play smoothly
through the Mac's own video engine, and Apple Log footage is shown in normal colour.
Mark moments, add notes and tags, save a frame as a photo, export speech as
TXT or SRT.

**4. Search.** Describe a scene ("airplane over the sea") and find it. Find the
second someone said a word, or the clip where a sign was in frame. All of it
runs on your Mac, without internet.

**5. Shot list.** Lay out the scenes of your video, drop a clip into each, and
start from templates like vlog, recipe or travel.

**6. Hand off.** Copy, clone or move your selection, write a second verified
backup, and get a ready project for Final Cut Pro, DaVinci Resolve or Premiere
Pro, with your folders, scenes, notes and tags intact. An MHL report goes with
it.

Your originals are never modified. Rejected clips stay on disk until you
choose to move them to the macOS Trash.

English, Turkish, German, French, Spanish, Portuguese, Japanese and Korean.
Apple Silicon (M1 and later), macOS 12+.

## Cull into folders with 1–9

The fastest part of Merceq is nine keys.

Select a clip and press an empty number, say **1**. Merceq asks for a name:
type "Interviews" and press Enter. From then on, **1** sends any clip to
Interviews. **2** might be "B-roll", **3** "Drone", **4** "For the client".
In the one-by-one viewer, each keypress files the clip and opens the next one,
so a whole card can be sorted without touching the mouse.

These folders are virtual. Nothing moves on disk while you sort, so you can
change your mind freely: put one clip in several folders, press the same
number again to take it out, or undo with ⌘Z.

When you export, the folders become real. Your selection is copied into a
project folder laid out by the folders you made, and your editor gets them
too: as bins in Premiere Pro, keyword collections in Final Cut Pro and keywords
in DaVinci Resolve. You sort once, with your keyboard, and the structure follows the
footage all the way into your edit.

## By the numbers

- One app in place of several: offload and verification, culling, review,
  on-device search, shot lists and hand-off to three editors
- A native Rust core, a React interface and Swift helpers for macOS
- 5,000+ automated tests, and measured: deliberately planted bugs in the
  file-handling code are caught 89–100% of the time
  ([details](HOW-WE-TEST.md#mutation-testing))
- Six months from the first prototype to a signed, notarized release
- 10 bundled native helper programs: video decoding, speech, on-screen text,
  visual search and more, all running locally
- Signed with Apple Developer ID and notarized by Apple

## How it's tested

See [HOW-WE-TEST.md](HOW-WE-TEST.md).

## Under the hood

- **Native core in Rust.** Scanning, copying, verification, the job scheduler
  and the database (SQLite) all live in a Rust core; the interface is React +
  TypeScript on Tauri 2.
- **10 bundled helper programs**, each doing one job outside the main app:
  FFmpeg/FFprobe for decoding, Whisper for speech with word-level timing, and
  native Swift helpers for on-screen text, visual search, ambient sound and the
  companion phone app.
- **Visual search that runs offline.** Every clip is turned into image
  embeddings on your Mac; typing "airplane" is a vector search, not a tag
  lookup. Speech and on-screen text are indexed the same way, locally.
- **A scheduler that respects your Mac.** Heavy work is sized to your RAM,
  visual indexing comes first, and speech and text reading follow in the
  background. The queue pauses while you're previewing a clip.
- **Native playback.** 4K HDR clips play through Apple's own video stack
  (AVPlayer), not a web video element.
- **Licensing that works offline.** Licenses are signed certificates bound to a
  key in your Mac's Secure Enclave, and there's no account. A quiet check with
  the license server keeps the certificate current; being offline never locks
  your library.
- **Signed updates.** Every update package is signed and checked against a key
  built into the app before it installs.

## Engineering notes

A few problems that took real work, without the code.

**4K HDR froze in a web video player.** The interface runs on a web view, and
its video element stuttered and froze on 4K HDR footage. Months went into
making lighter preview copies before the real fix became clear: play every clip
through Apple's native AVPlayer, embedded in the window. Previews now play the
original file smoothly; only the very heaviest clips still get a light preview.

**Camera cards don't support safe renaming.** Merceq never overwrites a file;
on macOS the clean way to guarantee that is an atomic "rename only if the name
is free". exFAT, the format almost every camera card uses, doesn't support it
and returns an error. A copy that worked on the Mac's own drive was rejected on
a card. Now every write that must not overwrite goes through one function that
falls back to a safe path on exFAT.

**A converted drive looked disconnected.** When a user reformatted a drive from
exFAT to APFS and copied the footage back, every clip showed as "not
connected": the volume had a new identity. Merceq now checks whether the
content is the same and reattaches the library to the new volume.

**Proving the tests actually catch bugs.** Thousands of tests mean little if
they pass no matter what. So every module that touches user files is mutation
tested: a tool plants deliberate bugs in the code, one at a time, and checks
that some test fails. On the card offload module, 9 out of 10 planted bugs
are caught by tests; the ones that slip through are reviewed and get new tests.

**Handing off to three editors, each with its own rules.** Final Cut Pro,
DaVinci Resolve and Premiere Pro each need a different file format, and each
is unforgiving in its own way. Every duration has to land on a frame boundary,
in the right frame rate: the project's for the timeline, the clip's own for
the source, or Final Cut warns that the edit isn't on a frame. Drop-frame
timecode has to be marked as such. An iPhone HDR (HLG) clip described as
standard Rec. 709 opens with blown-out colours, because Final Cut then doesn't
convert it; described correctly, it conforms on its own. Each of these was
found by opening real projects in the real apps, fixed, and locked in with a
test.

**A copy that survives a power cut.** Offload is built to be interrupted. If a
card is pulled, a drive disconnects or the Mac shuts down mid-copy, nothing
half-written is ever counted as done. When the card or the Mac comes back, the
job resumes where it stopped, and files that were already copied and verified
are not copied again.

**Heavy work that doesn't take over your Mac.** Visual indexing, speech
recognition and on-screen text reading are all heavy. A scheduler sizes the
work to the Mac's memory, runs visual indexing first so search becomes useful
quickly, and lets speech and text reading follow in the background. While
you're previewing a clip, the queue steps aside so playback comes first.

## Stack

| Layer | Technology |
|---|---|
| Core | Rust (scanning, copy and verify, scheduler, database) |
| Interface | React + TypeScript on Tauri 2 |
| Storage | SQLite, one local library per user |
| Native macOS | Swift helpers, AVPlayer, Keychain and Secure Enclave |
| Media | FFmpeg / FFprobe |
| Speech | Whisper, word-level timestamps |
| Search | On-device image and text embeddings, vector search |
| Release | Developer ID signing, Apple notarization, signed updates |

---

<p align="center">
  Designed and built solo in Türkiye by <a href="https://github.com/Vagatender">Mustafa Arslan</a> · <a href="https://vagastudio.io">Vaga Studio</a><br>
  <sub>No team, no funding. Built with Claude Code and Codex.</sub><br>
  <sub><a href="mailto:support@vagastudio.io">support@vagastudio.io</a></sub>
</p>
