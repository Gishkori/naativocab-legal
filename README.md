# NAATI Vocab website

This repository is the website for the **NAATI Vocab** iOS app, served by GitHub Pages at <https://naativocab.aagstudios.com>.

## Pages

- **[Home](https://naativocab.aagstudios.com/)** (`index.html`)
- **[Features](https://naativocab.aagstudios.com/features.html)** (`features.html`) - everything in the app, tab by tab
- **[Languages](https://naativocab.aagstudios.com/languages.html)** (`languages.html`) - the seven language tracks, entry counts and sample entries
- **[Free and Pro](https://naativocab.aagstudios.com/pro.html)** (`pro.html`) - what is free and what the one-time NAATIVocab Pro purchase adds
- **[Support](https://naativocab.aagstudios.com/support.html)** (`support.html`) - contact address and answers
- **[Privacy Policy](https://naativocab.aagstudios.com/privacy.html)** (`privacy.html`)
- **[Terms of Use](https://naativocab.aagstudios.com/terms.html)** (`terms.html`)

The app links to the two policy pages from Settings and from its purchase screen, and App Review reads them. Pushing to `main` publishes.

## How the pages are made

Every HTML file here, `sitemap.xml` and `robots.txt` are generated. Do not edit them in this repository: the next build overwrites them.

The sources are in the app repository: `Website/layout.html`, `Website/site.css`, `Website/pages/*.html`, `PRIVACY_POLICY.md` and `TERMS_OF_USE.md`. There, `python3 Tools/build_site.py` writes the site into this repository, and `python3 Tools/build_site.py --check` confirms that what is here matches the sources. Entry counts, sample entries, ranks and achievements are read from the app at build time.

`assets/` holds the screenshots, icons, Apple's App Store badge and the sharing card. `python3 Tools/prepare_site_images.py` in the app repository writes them.

The site loads no scripts, no fonts and no other third-party resources. The Privacy Policy says so; the check enforces it.

## About NAATI Vocab

NAATI Vocab is an iPhone app for learning vocabulary in seven languages - Urdu, Hindi, Punjabi, Mandarin, Cantonese, Arabic, and Spanish - each paired with English, including community vocabulary useful when studying for the NAATI CCL test. It does not offer mock exams or predict exam results.

The app is free to download, with an optional one-time in-app purchase ("NAATIVocab Pro") that unlocks the full vocabulary library and the Reverse Quiz and Speed Round modes.

## Contact

**Developer:** AAG Studios, Victoria, Australia
**Email:** naativocab@gmail.com

## Legal

© 2026 AAG Studios. All rights reserved.

NAATI Vocab is an independent educational application and is not affiliated with, endorsed by, or connected to NAATI (National Accreditation Authority for Translators and Interpreters).
