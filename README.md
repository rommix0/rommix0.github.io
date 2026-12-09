Source for [rommix0.github.io](https://rommix0.github.io): Anthony Bartman's landing page and portfolio.

The page lives in `index.md`; Jekyll on GitHub Pages builds it with the minimal theme.

`glottis/` is the Glottis TTS demo: a plain HTML page and `glottis_web.wasm`, built from the `web/` crate in the glottis-tts repository.

`prose2000/` is the Prose 2000 Reborn demo: a plain HTML page and `prose.wasm`, built with `src/web/build.sh` in the
prose2000_reborn repository.

`apollo2/` is the Dolphin Apollo II Reborn demo: a plain HTML page and `apollo2.wasm`, built with `src/web/build.sh` in
the Dolphin-Apollo-II-Reborn repository.

`mitalk/` is the MITalk Reborn demo: a plain HTML page, `mitalk.wasm`, and `lexicon.tsv` with its CMUdict license,
built with `make -C c web` in the mitalk_reborn repository.

`dectalk/` is the DECtalk DTC-01 Reborn demo: a plain HTML page, `dectalk.js` and `dectalk.wasm`, built with
`src/web/build.sh` (Emscripten) in the DECtalk-DTC-01-Reborn repository.

`openbst/` is the BeSTspeech demo: a plain HTML page, `bst.js` and `bst.wasm`, built with `make web`
(Emscripten) in the openbst repository.
