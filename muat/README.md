# MUAT

MUAT ("fits" in Indonesian) makes photos small enough to upload, 2 MB by default, without sending them to anyone's server. I made it for ID card and passport photos.

## Use it

Download this repository, keep the files together, and double-click `index.html`. It opens in your browser and works without internet.

1. Set the size limit under the photo area, and pick JPG, JPEG or PDF. JPG and JPEG are the same format with a different file ending. **One PDF for all** puts every photo in one PDF, and the size limit then counts for the whole file.
2. Choose, drop or paste your photos.
3. Press **Check** to make sure the small text is still readable, then **Save**.

## How it keeps the best quality

- If a JPG already fits, the picture is left untouched.
- If not, MUAT looks for the highest JPG quality that fits at full size.
- It only reduces the dimensions when the quality would otherwise get low enough to smudge small text.

1 MB is counted as 1,000,000 bytes, the stricter definition, so results fit on sites that use either one.

## Privacy

- Photos are processed by your browser, in memory. There is no server and no tracking.
- The `Content-Security-Policy` line at the top of `index.html` stops the page from sending data anywhere. It can only load its own files.
- Location, phone model and date are removed from saved photos.
- `.gitignore` blocks image files, so a test photo is not committed by accident.

## Change the look

Edit the values under `MAKE IT YOURS` at the top of `index.html`.

The fonts are Almendra SC, IM Fell English and Work Sans. They are stored inside `index.html`, and their licenses are in `FONT-LICENSES.txt`.

## iPhone HEIC photos

HEIC photos are converted to JPG, JPEG or PDF on your device. This uses `heic.js`, so keep that file in the same folder as `index.html`. Without it, everything except HEIC still works.

## License

The code is under the MIT License (see `LICENSE`). The fonts keep their own license, the SIL Open Font License (see `FONT-LICENSES.txt`). `heic.js` is libheif-js, under the LGPL-3.0 (see `HEIC-LICENSE.txt`).
