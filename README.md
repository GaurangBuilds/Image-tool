# Image Tool

Offline image compressor and converter in one file. Open `image-tool.html` in Chrome, Edge, Firefox or Safari, drop images in, and download. No server, no uploads, no dependencies.

Features: convert to WebP / JPEG (.jpg) / PNG / AVIF, quality slider, resize to fit, centered crop by ratio, rotate, flip, batch download as .zip.

How it works: each image is decoded in the browser, drawn onto a canvas (crop, rotate, resize), then encoded with `canvas.toBlob`. The zip is built in plain JavaScript.

Note: Safari can't encode WebP/AVIF and falls back to PNG (the app warns you). Chrome supports all formats.

## v2: Image, Video and Audio studios
Tabs at the top switch between modules. Video is re-encoded in real time with canvas + MediaRecorder (MP4 in Chrome/Edge/Safari when supported, else WebM). Audio is rendered with the Web Audio API and saved as WAV.
