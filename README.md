# NAATI Vocab website

This repository is the website for the **NAATI Vocab** iOS app, served by GitHub Pages at <https://naativocab.aagstudios.com>.

## Pages

- **[Home](https://naativocab.aagstudios.com/)** (`index.html`) - what the app is, what is free and what NAATIVocab Pro adds, and how to get support
- **[Privacy Policy](https://naativocab.aagstudios.com/privacy.html)** (`privacy.html`)
- **[Terms of Use](https://naativocab.aagstudios.com/terms.html)** (`terms.html`)

The app links to the two policy pages from Settings and from its purchase screen, and App Review reads them. Pushing to `main` publishes.

## How the pages are made

`privacy.html` and `terms.html` are generated files. Do not edit them here. Their sources are `PRIVACY_POLICY.md`, `TERMS_OF_USE.md` and `Tools/legal_page_template.html` in the app repository. There, run `python3 Tools/render_legal_pages.py`, copy the two HTML files into this repository, and run `python3 Tools/render_legal_pages.py --check` to confirm the copies match.

`index.html` is written by hand and lives only here. Its header, footer and colours match the legal-page template, so change both together. The seven "interpreter" entries on it are copied from the app's vocabulary packs.

The site loads no scripts, no fonts and no other third-party resources. The Privacy Policy says so; keep it true.

## About NAATI Vocab

NAATI Vocab is an iPhone app for learning vocabulary in seven languages - Urdu, Hindi, Punjabi, Mandarin, Cantonese, Arabic, and Spanish - each paired with English, including community vocabulary useful when studying for the NAATI CCL test. It does not offer mock exams or predict exam results.

The app is free to download, with an optional one-time in-app purchase ("NAATIVocab Pro") that unlocks the full vocabulary library and the Reverse Quiz and Speed Round modes.

## Contact

**Developer:** AAG Studios, Victoria, Australia
**Email:** naativocab@gmail.com

## Legal

© 2026 AAG Studios. All rights reserved.

NAATI Vocab is an independent educational application and is not affiliated with, endorsed by, or connected to NAATI (National Accreditation Authority for Translators and Interpreters).
