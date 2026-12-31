# Teum audio packs

Downloadable Korean and English audio for **틈 · Teum**.

Made by [gapp](https://www.gapp.in).

The Android app reads [catalog.json](catalog.json) and downloads versioned ZIPs from [Releases](https://github.com/ganeshapp/teum-assets/releases). No GitHub login or API token is required. Downloaded packs work offline.

## Available packs

The sentence library contains **5,314 lessons in 213 packs** of up to 25. Use **Teum 1.3 or newer** and tap **Your audio shelf → refresh** to load the full catalogue. This library covers sentence lessons only.

- **First little conversations:** 25 guided lessons in Voice A, about 6.5 MB to download. Whole sentence, meaning, key words, phrase practice, sentence build-up, and recall. Recordings are 64 kbps AAC-LC, mono, 44.1 kHz in M4A containers.
- **Speak any Korean:** optional Supertonic 3 int8 model, about 124 MB to download / 145 MB installed. Enables arbitrary words, pasted text, custom lessons, and Voice B entirely on the device. Prepared lesson packs work without it.

This repository intentionally contains public workplace Korean lesson content. Learning progress and text pasted into the app are never uploaded here.

## Adding packs

See [FORMAT.md](FORMAT.md). Publish each new ZIP under a new release tag or revisioned filename, then update the catalogue. Do not overwrite an existing revision: installed apps depend on the recorded SHA-256 and file sizes. Keep old release assets available for older app catalogues.

The app bundles a catalogue snapshot and a tiny first lesson. It only checks this repository when the user asks to refresh or download. Deleting audio from the phone preserves learning progress.

## Voice notices

Model: [Supertonic 3](https://huggingface.co/Supertone/supertonic-3), converted by [sherpa-onnx](https://k2-fsa.github.io/sherpa/onnx/tts/all/Korean/supertonic-3-ko.html). The voice ZIP includes the model's BigScience Open RAIL-M license and upstream MIT code notice. These notices are also available in the app's open-source licenses.

## Sentence library rollout

<!-- library-progress:start -->
**5,314 sentence lessons in 213 packs are available now.** The full batch covers 5,314 lessons in 213 packs. Generation is complete.

Requires **Teum 1.3 or newer**. Open **Your audio shelf → refresh** in the app to see newly published packs. Download only the packs you want to keep offline.
<!-- library-progress:end -->


## Life in Korea

### V3 · Everyday

Teum 1.7 opens on [30 new half-hour lessons](https://github.com/ganeshapp/teum-assets/releases/tag/life-in-korea-v3). Meet a neighbour, change trains, look for a flat, make weekend plans, describe a sore knee or deal with a delivery mix-up. Listen for a detail, say your part, then compare it with the recorded conversation.

See the [lesson guide](life-v3-plan.json) and [publication status](life-v3-status.json). The [combined catalogue](life-course-v3.json) supports all 90 lessons. Each V3 lesson downloads separately, around 11–14 MB. All three listening modes use that single file. Individual reference clips are included, even for phrases from previous lessons.

### V2 · Patterns

The [building-block course](https://github.com/ganeshapp/teum-assets/releases/tag/life-building-blocks-v1) contains another 30 lessons based on reusable Korean sentence patterns. Teum 1.6 continues to read the [V2 catalogue](life-course-v2.json).

### V1 · Original

All **30 lessons are available — 15 hours of everyday Korean** — in [the Life in Korea release](https://github.com/ganeshapp/teum-assets/releases/tag/life-in-korea-v1). Requires Teum 1.4 or later. Open **Life in Korea → refresh**; no new APK is needed for lessons 3–30.

The [30-lesson plan](life-course-plan.json) builds from greetings, introductions, cafés, and directions to transport, food, friendships, routines, appointments, practical problems, and connected conversations. Every lesson includes two-voice conversations, cumulative recall, speaking pauses, brief pattern explanations, and practice taking both roles. The approved first two recordings are unchanged.

Download lessons separately (about 5–8 MB each). The [course catalogue](life-course.json) carries exact timelines and searchable sentence, vocabulary, and grammar references with individual audio. [Publication status](life-course-status.json) confirms the full course is complete.

Each independent ZIP contains `lesson.m4a`, `reference/*.m4a`, and `reference.json`. The app plays the compressed continuous track directly. Removing a download keeps the readable references and the listening bookmark. Catalogue entries include immutable URLs, sizes, exact extraction allowlists, and SHA-256 checksums. The existing workplace catalogue is unchanged.
