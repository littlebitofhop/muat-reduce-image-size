# MUAT

MUAT ("fits" in Indonesian) makes photos small enough to upload, 2 MB by default, without sending them to anyone's server. I made it for ID card and passport photos.

## Use it

Download `index.html` and double-click it. It opens in your browser and works without internet.

1. Set the size limit under the photo area.
2. Choose, drop or paste your photos.
3. Press **Check** to make sure the small text is still readable, then **Save**.

## How it keeps the best quality

- If a photo already fits, the picture is left untouched.
- If not, MUAT looks for the highest JPG quality that fits at full size.
- It only reduces the dimensions when the quality would otherwise get low enough to smudge small text.

1 MB is counted as 1,000,000 bytes, the stricter definition, so results fit on sites that use either one.

## Privacy

- Photos are processed by your browser, in memory. There is no server and no tracking.
- The `Content-Security-Policy` line at the top of `index.html` makes the browser block network requests from the page.
- Location, phone model and date are removed from saved photos.
- `.gitignore` blocks image files, so a test photo is not committed by accident.

## Change the look

Edit the values under `MAKE IT YOURS` at the top of `index.html`.

The fonts are Almendra SC, IM Fell English and Work Sans. They are stored inside `index.html`, and their licenses are in `FONT-LICENSES.txt`.

## Known limits

HEIC photos from iPhones only open in browsers that support them, such as Safari. In other browsers, export the photo as JPG first.

## License

The code is under the MIT License (see `LICENSE`). The fonts keep their own license, the SIL Open Font License (see `FONT-LICENSES.txt`).
