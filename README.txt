FZ Explainer Studio - https://faizalmansur2.github.io/FZ-Video-Extractor/
Created by Faizal Mansur with AI

index.html            the app
vendor/ffmpeg*/       video converter (ffmpeg.wasm) - only used for videos the browser can't play, and for PowerPoint-ready MP4 export
vendor/rnnoise/       AI speech noise reduction (RNNoise)
vendor/tesseract/     text reader for frames (Tesseract OCR, English)

Everything runs in the browser; the libraries are hosted here so a blocked CDN doesn't break the app.
Open the app from its GitHub Pages address, not by double-clicking index.html.
Licences: @ffmpeg/ffmpeg MIT, @ffmpeg/core (FFmpeg incl. x264) GPL, @shiguredo/rnnoise-wasm BSD-3, tesseract.js Apache-2.0.
