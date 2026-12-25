Source for [rommix0.github.io](https://rommix0.github.io): Anthony Bartman's landing page and portfolio.

The homepage is `index.html`. Jekyll on GitHub Pages wraps it and every demo page in `_layouts/default.html`, which holds
the header, the contact footer and the sharing tags. All styles are in `assets/site.css`. The font is IBM Plex Sans,
under the license in `assets/fonts/`.

Each demo's `index.html` here starts with Jekyll front matter (`demo: true`) and has no `<head>` of its own. When updating
a demo from its repository, copy the `.wasm` and `.js` files, but do not replace `index.html`.

`glottis/` is the Glottis TTS demo: an HTML page and `glottis_web.wasm`, built from the `web/` crate in the glottis-tts repository.

`prose2000/` is the Prose 2000 Reborn demo: an HTML page and `prose.wasm`, built with `src/web/build.sh` in the
prose2000_reborn repository.

`apollo2/` is the Dolphin Apollo II Reborn demo: an HTML page and `apollo2.wasm`, built with `src/web/build.sh` in
the Dolphin-Apollo-II-Reborn repository.

`mitalk/` is the MITalk Reborn demo: an HTML page, `mitalk.wasm`, and `lexicon.tsv` with its CMUdict license,
built with `make -C c web` in the mitalk_reborn repository.

`dectalk/` is the DECtalk DTC-01 Reborn demo: an HTML page, `dectalk.js` and `dectalk.wasm`, built with
`src/web/build.sh` (Emscripten) in the DECtalk-DTC-01-Reborn repository.

`openbst/` is the BeSTspeech demo: an HTML page, `bst.js` and `bst.wasm`, built with `make web`
(Emscripten) in the openbst repository.

`parrot/` is the Talking Parrot demo: an HTML page, `parrot.js` and `parrot.wasm`, built with `build_web.bat` in the
sb-parrot-win repository.
