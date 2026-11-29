FZ Explainer Studio - upload instructions (GitHub Pages)

Upload EVERYTHING in this folder to your GitHub Pages repository, keeping the folder structure:

  index.html
  vendor/ffmpeg/        (7 small .js files - video converter)
  vendor/ffmpeg-core/   (ffmpeg-core.js + ffmpeg-core.wasm.part0 + .part1)

On github.com: open the repo -> Add file -> Upload files -> drag the whole folder contents in -> Commit.
Each file is under GitHub's 25 MB browser-upload limit (the 32 MB converter is split in two parts on purpose).

Open the app from its GitHub Pages address (https://faizalmansur2.github.io/<repo>/), not by double-clicking
index.html - the converter can't start from a local file:// page.

The vendor folder is only used when a video can't be played directly (e.g. HEVC/H.265 phone videos, AVI, WMV).
Licences: @ffmpeg/ffmpeg (MIT), @ffmpeg/core (FFmpeg build incl. x264, GPL).
