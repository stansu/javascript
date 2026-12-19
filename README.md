# javascript

> 🌐 English | [繁體中文](README.zh-TW.md)

A small legacy frontend experiment from 2016: `finding_character.html` is a self-contained XHTML + JavaScript personality assessment form ("發現性格", "Discover your character"). It contains 40 questions with four ranked selections per question, prevents duplicate selections inside a question, sums the two highest-ranked choices into one of 16 four-letter type results, and reveals the matching description once every question is complete.

The page is a single file with no build step or dependencies.

## Usage

Open `finding_character.html` in a browser (double-click works). Answer all 40 questions; when they are complete the matching personality-type description becomes visible. The content is in Traditional Chinese.

## Tests / verification

No automated tests. Verify manually:

- Open the file and complete a session; confirm selecting the same option twice in one question is prevented (each option is disabled in the other selectors).
- Complete all 40 questions and inspect which type/description is revealed; try leaving one question incomplete and confirm nothing is revealed.
- Check the browser console for errors.

## Notes

This is an early UI/JS experiment, not a production app; it has no responsive layout or accessibility work. The repository's other file is `LICENSE`.

## License

GPL-3.0 — see `LICENSE`.
