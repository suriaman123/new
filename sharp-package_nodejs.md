# `sharp` — Image Processing for Node.js

## 1. What is it?

`sharp` is a Node.js library that **resizes, converts and edits images quickly**. It is built on **libvips**, a C library that processes images in small streaming chunks instead of loading the whole picture into memory. That makes it typically several times faster and lighter on memory than older tools like ImageMagick-based wrappers.

Think of it as "Photoshop's resize and export, but as code you can run on 1,000 photos at once".

**It is a build-time / server-side tool.** It runs in Node (on your computer, in a script, or on a server). It does **not** run in the browser. Visitors to a static site only ever see the output files.


## 2. Install

```bash
npm install sharp        
```

Notes:

- Prebuilt binaries are downloaded automatically for Windows, macOS and Linux. No compiler needed.
- Newer npm versions may print an `allow-scripts` warning for `sharp`. It is usually safe to ignore, because the prebuilt binaries arrive as separate packages. If sharp fails to load, run `npm approve-scripts sharp` and reinstall.
- Run `npm audit` now and then. Sharp bundles native libraries (libvips etc.), so old versions can get security advisories. Upgrading to the latest version fixes them.


## 3. The core idea: a chain

Every sharp job has the same shape:

```
input  →  operations (resize, rotate, effects…)  →  output format  →  save
```

```js
await sharp("photo.jpg")                    // 1. input
  .resize({ width: 640 })                   // 2. operation
  .webp({ quality: 76 })                    // 3. output format
  .toFile("small.webp");                    // 4. save
```

Everything is **asynchronous** (returns a Promise), so use `await` inside an `async` function. The original file is **never modified**. You always write to a new file.


## 4. Common recipes

### 4.1 Read information about an image

```js
const meta = await sharp("photo.jpg").metadata();
console.log(meta.width, meta.height, meta.format); // 4000 3000 "jpeg"
```

Useful fields: `width`, `height`, `format`, `orientation` (EXIF), `hasAlpha`, `space`.

### 4.2 Resize and keep the aspect ratio

```js
await sharp("photo.jpg")
  .resize({ width: 640 })       // height is calculated automatically
  .toFile("w640.jpg");
```

### 4.3 Don't make small images bigger

```js
await sharp("photo.jpg")
  .resize({ width: 1600, withoutEnlargement: true })
  .toFile("out.jpg");
```

If the source is only 800px wide, it stays 800px instead of being blurrily stretched.

### 4.4 Fit modes: crop to a square, or fit inside a box

```js
// Square thumbnail, cropped from the centre
await sharp("photo.jpg")
  .resize(300, 300, { fit: "cover", position: "centre" })
  .toFile("square.jpg");

// Fit inside an 800×800 box without cropping (result: 800×600 for a 4:3 photo)
await sharp("photo.jpg")
  .resize(800, 800, { fit: "inside" })
  .toFile("inside.jpg");
```

| `fit` value | What it does |
|---|---|
| `cover` (default) | Fills the box exactly, **crops** the overflow |
| `contain` | Fits whole image in the box, adds padding (letterbox) |
| `inside` | Fits inside the box, keeps ratio, **no padding or crop** |
| `outside` | Covers the box, keeps ratio, no crop (may exceed the box) |
| `fill` | Stretches to the exact size (distorts) |

### 4.5 Convert formats

```js
await sharp("photo.jpg").webp({ quality: 76 }).toFile("photo.webp");
await sharp("photo.jpg").avif({ quality: 50 }).toFile("photo.avif");
await sharp("photo.png").jpeg({ quality: 80, mozjpeg: true }).toFile("photo.jpg");
await sharp("photo.jpg").png({ compressionLevel: 9 }).toFile("photo.png");
```

### 4.6 Fix phone-photo rotation

Phones often store a photo sideways and add an EXIF "orientation" tag that tells viewers to rotate it. When you resize and re-save, that tag can be lost, and the image appears sideways. **Call `.rotate()` with no arguments** to apply the EXIF rotation to the actual pixels:

```js
await sharp("IMG_1234.jpg")
  .rotate()                // auto-orient using EXIF
  .resize({ width: 640 })
  .toFile("fixed.jpg");
```

Manual rotation also works:

```js
await sharp("photo.jpg").rotate(90).toFile("r90.jpg");  // 4000×3000 → 3000×4000
```

### 4.7 Crop a region

```js
await sharp("photo.jpg")
  .extract({ left: 100, top: 100, width: 500, height: 400 })
  .toFile("crop.jpg");
```

### 4.8 Effects

```js
await sharp("photo.jpg")
  .resize(400)
  .grayscale()
  .blur(2)
  .sharpen()
  .toFile("fx.jpg");
```

### 4.9 Add a watermark or overlay

```js
await sharp("photo.jpg")
  .resize(800)
  .composite([{ input: "logo.png", gravity: "southeast" }])
  .toFile("marked.jpg");
```

### 4.10 Get a Buffer instead of a file

Handy when sending an image from a server or saving it to a database:

```js
const buffer = await sharp("photo.jpg").resize(100).png().toBuffer();
```

### 4.11 Make several sizes from one image

Use `.clone()` so the file is only read once:

```js
const base = sharp("photo.jpg");
for (const w of [320, 640, 1280]) {
  await base.clone().resize({ width: w }).webp().toFile(`photo-${w}.webp`);
}
```

### 4.12 Process a whole folder

```js
const fs = require("fs");
const sharp = require("sharp");

fs.mkdirSync("out", { recursive: true });

for (const file of fs.readdirSync("in")) {
  if (!/\.(jpe?g|png)$/i.test(file)) continue;       // only images
  await sharp(`in/${file}`)
    .rotate()
    .resize({ width: 640, withoutEnlargement: true })
    .webp({ quality: 76 })
    .toFile(`out/${file}.webp`);
}
```

### 4.13 Handle errors

A single broken file shouldn't crash a whole batch:

```js
try {
  await sharp("maybe-corrupt.jpg").resize(640).toFile("out.webp");
} catch (err) {
  console.warn("Skipped:", err.message);   // e.g. "Input file is missing: ..."
}
```

## 5. Real example: this project (`Ich_gehe_draussen`)

My photo log site makes two small copies of every photo so pages load fast. This is the core of `script/generate-manifest.js`:

```js
const THUMB_SIZES = {
  sm: { width: 640,  quality: 76 },   // trail, grid, archive, map, gallery tiles
  md: { width: 1600, quality: 80 },   // detail header + lightbox
};

for (const [name, { width, quality }] of Object.entries(THUMB_SIZES)) {
  await sharp(srcPath)
    .rotate()                                   // respect phone orientation
    .resize({ width, withoutEnlargement: true })
    .webp({ quality })
    .toFile(`${outDir}/${file}.${name}.webp`);
}
```

**Result:** a 3 MB phone photo became roughly a 50 KB small copy and a 240 KB medium copy. Pages and galleries load much faster, and the original is still available through an "Open original" link.

**Lessons learned from this project:**

- Make thumbnails **separately** from the originals (a `thumbs/` folder), so originals are never touched.
- **Skip work that's already done:** compare file modified times and only regenerate if the source is newer.
- **Always have a fallback.** If a thumbnail is missing, show the original rather than a broken image.
- A lightbox that opens full 3 MB originals feels slow. Show a medium copy and link to the original.

## 6. Typical use cases

| Use case | What you'd do with sharp |
|---|---|
| **Website / blog thumbnails** | Generate small WebP copies at build time |
| **Responsive images** | Make several widths (320 / 640 / 1280) for `srcset` |
| **User avatar uploads** | `resize(256, 256, { fit: "cover" })` on the server, save as JPEG/WebP |
| **Photo gallery / portfolio** | Batch-convert originals, fix rotation, add watermark |
| **E-commerce product images** | Square crops with a white background (`fit: "contain"`, `background`) |
| **Open Graph / social share images** | Resize to 1200×630 and overlay a logo with `composite` |
| **Reducing storage / bandwidth** | Convert JPEG/PNG → WebP/AVIF at a chosen quality |
| **Image checks** | Read `metadata()` to reject images that are too small or the wrong format |

## 7. Choosing a format and quality

| Format | Notes |
|---|---|
| **JPEG** | Works everywhere; good for photos |
| **PNG** | Lossless; use for graphics, screenshots, transparency. Large for photos |
| **WebP** | Smaller than JPEG at similar quality; supported by all modern browsers. **Good default for the web** |
| **AVIF** | Often the smallest, but slower to create; support is good in modern browsers |
| **GIF / SVG** | Animated or vector, so usually left alone and not resized |

Quality rule of thumb: **70–80** is usually visually fine for web photos. Lower is smaller, higher is larger with diminishing returns. Always eyeball the result.

## 8. Gotchas and tips

- **Async everywhere.** Forgetting `await` means the file may not exist yet when the next line runs.
- **Don't overwrite the input.** Writing to the same file you're reading from fails or corrupts it. Use a separate output path.
- **Re-encoding loses quality.** Each lossy save (JPEG/WebP) discards a little detail, so always resize from the **original**, never from an earlier thumbnail.
- **Animated GIF/WebP:** by default only the first frame is processed. Use `sharp(file, { animated: true })` if you need to keep animation.
- **Many large files at once:** sharp is fast, but processing hundreds of 20 MP photos in parallel can use a lot of memory. A simple `for ... await` loop (one at a time) is safe.
- **Colour/transparency:** converting a transparent PNG to JPEG gives a black background unless you use `.flatten({ background: "#fff" })` first.
- **Not for video.** Sharp only handles still images. Use `ffmpeg` for video thumbnails or conversion.

## 9. Quick reference

```js
sharp(input)                                 // path | Buffer
  .rotate()                                  // auto-orient (EXIF) or .rotate(90)
  .resize({ width, height, fit, withoutEnlargement })
  .extract({ left, top, width, height })     // crop
  .grayscale() .blur(n) .sharpen()           // effects
  .composite([{ input, gravity }])           // overlay
  .flatten({ background: "#fff" })           // remove transparency
  .jpeg({ quality }) | .png() | .webp({ quality }) | .avif({ quality })
  .toFile(path)   // → info { width, height, size, format }
  .toBuffer()     // → Buffer
  .metadata()     // → info about the input (use on its own, not at the end of a chain)
  .clone()        // reuse the same input for another output
```

## 10. Links

- Official docs: https://sharp.pixelplumbing.com
- API reference (resize, output, operations, composite): https://sharp.pixelplumbing.com/api-resize
- Source / issues: https://github.com/lovell/sharp


> written using Claude AI.