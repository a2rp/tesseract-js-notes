# Chapter 009: Supported Image Inputs and File Handling

## Goals

Choose an input form that fits the environment, handle browser-selected files safely, and understand common URL and image-decoding problems.

## Image-like inputs

The Tesseract.js API accepts several image-like values. Depending on runtime and version, common forms include a URL/path string, browser `HTMLImageElement`, `HTMLCanvasElement`, `HTMLVideoElement`, `CanvasRenderingContext2D`, `File`, `Blob`, Node.js `Buffer`, or `OffscreenCanvas`. Check the official image-format documentation and installed TypeScript definitions for the exact supported inputs in your version.

Choose the representation your app already has:

- Browser file picker: pass the selected `File`.
- Image preview: pass an image element or its canvas rendering.
- Cropped/adjusted image: pass a canvas after drawing the desired region.
- Node program: pass a local path or buffer, depending on the API and runtime setup.
- Remote image: use a URL only when it is reachable by the runtime and permitted by browser cross-origin rules.

Avoid unnecessary conversions. Converting a `File` to a base64 data URL creates a larger string and copies data. Pass the supported `File` or `Blob` directly when possible.

## Browser file selection

```html
<input id="photo" type="file" accept="image/png,image/jpeg,image/webp">
```

The `accept` attribute helps the file picker filter choices, but it is not a security validation. A user or script can still provide unexpected data. Validate the file before processing:

```js
function validateImageFile(file) {
  const allowedTypes = new Set(['image/jpeg', 'image/png', 'image/webp']);
  const maxBytes = 10 * 1024 * 1024;

  if (!file) throw new Error('Choose an image.');
  if (!allowedTypes.has(file.type)) throw new Error('Choose a JPEG, PNG, or WebP image.');
  if (file.size === 0) throw new Error('The selected file is empty.');
  if (file.size > maxBytes) throw new Error('The image must be 10 MB or smaller.');
  return file;
}

const file = validateImageFile(document.querySelector('#photo').files?.[0]);
const result = await worker.recognize(file);
```

Browser-provided MIME type is useful for basic UI checks but should not be treated as proof of file contents on a server. A server should inspect and safely decode uploads, enforce limits, and avoid trusting filenames.

## URLs and CORS

Passing a remote URL may be convenient, but a browser can only fetch it when the remote server allows the request under Cross-Origin Resource Sharing (CORS) rules. A URL that opens in a tab may still fail when fetched by JavaScript. For private images, avoid putting secret tokens in a URL that can leak through logs or browser history. Prefer a user-selected file or a controlled authenticated upload flow.

For local development, a same-origin URL is often simplest:

```js
const { data } = await worker.recognize('/samples/sign.png');
```

This assumes the development server actually serves `samples/sign.png` at that URL and the installed library handles it as expected. Test in the target browser; a filesystem path and an HTTP URL are not interchangeable.

## Canvas inputs

Canvas is useful when you want to crop or resize before recognition:

```js
const canvas = document.createElement('canvas');
canvas.width = cropWidth;
canvas.height = cropHeight;
const ctx = canvas.getContext('2d');
if (!ctx) throw new Error('Canvas is not available.');
ctx.drawImage(imageElement, sourceX, sourceY, cropWidth, cropHeight,
              0, 0, cropWidth, cropHeight);

const { data } = await worker.recognize(canvas);
```

The `drawImage` source rectangle and output rectangle use pixels. Check canvas dimensions, handle image load errors, and be aware of cross-origin images: drawing a remote image without the appropriate CORS permissions can taint the canvas, preventing certain reads/exports. A canvas can also consume significant memory when very large.

## Node.js paths and buffers

In Node.js, use a path relative to the process working directory only when you know where the script will run:

```js
import { readFile } from 'node:fs/promises';
import { createWorker } from 'tesseract.js';

const imageBuffer = await readFile('./sample.png');
const worker = await createWorker('eng');
try {
  const { data } = await worker.recognize(imageBuffer);
  console.log(data.text);
} finally {
  await worker.terminate();
}
```

Use buffers when you already read or receive file bytes. For user uploads, enforce byte-size limits before loading a complete file into memory; a large image can use much more memory after decoding than its compressed file size suggests.

## A reliable input checklist

1. Confirm that the file exists or the browser selection is not empty.
2. Validate the allowed type and size for the product.
3. Confirm that the image decodes and has nonzero dimensions.
4. Avoid converting to base64 unless another API specifically needs it.
5. For remote inputs, test network access and CORS in the actual browser.
6. Keep the original file available so a user can compare output and retry.

## Exercises

1. Why is `accept="image/*"` not enough validation?
2. A browser can display a remote image, but Tesseract.js cannot use it. What could explain the difference?
3. When might a canvas be a helpful input?
4. Why can an image with a small compressed file size still use a lot of memory?

### Answers

1. It is a picker hint, not a guarantee about the bytes. Validate type and size in code; server-side handlers must independently inspect uploads.
2. The image host may not permit cross-origin JavaScript access, or the URL may require credentials/headers that are not available to the OCR code.
3. When cropping a region, applying a controlled resize, or passing an already-rendered browser image to OCR.
4. Decoded pixels take memory based on width, height, and color channels. Compression reduces network/storage bytes but does not reduce the full decoded pixel grid proportionally.

## Challenge: accept one safe browser file

Create a file input workflow that accepts JPEG/PNG only, limits files to 5 MB, reports a friendly error, and passes the validated `File` directly to `worker.recognize`.

### One solution

```js
function getImageFile(input) {
  const file = input.files?.[0];
  if (!file) throw new Error('Choose an image first.');
  if (!['image/jpeg', 'image/png'].includes(file.type)) {
    throw new Error('Use a JPEG or PNG image.');
  }
  if (file.size > 5 * 1024 * 1024) {
    throw new Error('Choose an image smaller than 5 MB.');
  }
  return file;
}

try {
  const file = getImageFile(document.querySelector('#photo'));
  const { data } = await worker.recognize(file);
  output.textContent = data.text;
} catch (error) {
  status.textContent = error.message;
}
```

This is client-side input handling for user experience. If the file is uploaded to a server, validate it again on the server.

## Key takeaways

- Use supported image-like values directly when possible.
- Browser picker hints are not security checks; validate type and size.
- Remote URLs can fail because of CORS, authentication, or reachability.
- Canvas and decoded images can use much more memory than the compressed file.

## References

- [Tesseract.js supported image formats](https://github.com/naptha/tesseract.js/blob/master/docs/image-format.md)
- [MDN: File API](https://developer.mozilla.org/en-US/docs/Web/API/File_API)
- [MDN: CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
