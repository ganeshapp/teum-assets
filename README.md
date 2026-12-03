# Teum audio packs

Downloadable Korean and English audio for **틈 · Teum**.

Made by [gapp](https://www.gapp.in).

The Android app reads [catalog.json](catalog.json) and downloads versioned ZIPs from [Releases](https://github.com/ganeshapp/teum-assets/releases). No GitHub login or API token is required. Downloaded packs work offline.

## Available packs

The sentence library is expanding in packs of up to 25. Use **Teum 1.3 or newer** and tap **Your audio shelf → refresh** to see new packs as they finish. The APK does not need to change for each batch. This expansion covers sentence lessons only.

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

Two original 30-minute pilot lessons are available in [the Life in Korea release](https://github.com/ganeshapp/teum-assets/releases/tag/life-in-korea-v1): **A little Korean** and **Where we call home**. Requires Teum 1.4 or later. The [course catalogue](life-course.json) carries the timelines and sentence, vocabulary, and grammar references. The [30-lesson plan](life-course-plan.json) shows the full progression; lessons 3–30 are planned, not recorded yet.

Each independent ZIP contains `lesson.m4a`, `reference/*.m4a`, and `reference.json`. The app plays the compressed continuous track directly. Removing a download keeps the readable references and the listening bookmark. Catalogue entries include immutable URLs, sizes, exact extraction allowlists, and SHA-256 checksums. The existing workplace catalogue is unchanged.
