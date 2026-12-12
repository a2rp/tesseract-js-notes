# Chapter 020: Browser File Upload and Drag and Drop

## Goals

Build a browser image intake flow that accepts a file, validates it, previews it, runs OCR, and gives the user clear feedback.

## Start with a normal file input

The file input is the standard, accessible way to let a user select an image. A drag-and-drop area can be added as a shortcut, but it should not replace the file picker or keyboard-accessible interaction.

```html
<label for="image-file">Choose a text image</label>
<input id="image-file" type="file" accept="image/png,image/jpeg,image/webp">
<div id="drop-zone" tabindex="0" aria-label="Drop an image here or use the file picker">
  Drop an image here
</div>
<img id="preview" alt="Preview of selected image" hidden>
<button id="read" type="button">Recognize text</button>
<p id="status" role="status" aria-live="polite"></p>
<pre id="text-output"></pre>
```

The `accept` attribute improves the picker experience, but JavaScript must still validate the selected file. For a user-facing demo, a 10 MB cap and a small image MIME allowlist are reasonable starting points; choose limits based on the target device and test set.

## Validate, preview, and clean up

```js
const input = document.querySelector('#image-file');
const dropZone = document.querySelector('#drop-zone');
const preview = document.querySelector('#preview');
const button = document.querySelector('#read');
const status = document.querySelector('#status');
const output = document.querySelector('#text-output');
let selectedFile = null;
let previewUrl = null;

function acceptImage(file) {
  if (!file) throw new Error('Choose an image first.');
  if (!['image/png', 'image/jpeg', 'image/webp'].includes(file.type)) {
    throw new Error('Choose a PNG, JPEG, or WebP image.');
  }
  if (file.size === 0 || file.size > 10 * 1024 * 1024) {
    throw new Error('Choose a non-empty image smaller than 10 MB.');
  }

  selectedFile = file;
  if (previewUrl) URL.revokeObjectURL(previewUrl);
  previewUrl = URL.createObjectURL(file);
  preview.src = previewUrl;
  preview.hidden = false;
  output.textContent = '';
  status.textContent = `Selected ${file.name}`;
}

input.addEventListener('change', () => {
  try { acceptImage(input.files?.[0]); }
  catch (error) { status.textContent = error.message; }
});

dropZone.addEventListener('dragover', (event) => event.preventDefault());
dropZone.addEventListener('drop', (event) => {
  event.preventDefault();
  try { acceptImage(event.dataTransfer.files?.[0]); }
  catch (error) { status.textContent = error.message; }
});

window.addEventListener('beforeunload', () => {
  if (previewUrl) URL.revokeObjectURL(previewUrl);
});
```

`URL.createObjectURL` creates a temporary URL for a local file. Revoke the previous URL when replacing the preview and release it when the page is done. If the browser supports replacing `input.files` but the app doesn't need that, keep the dropped file in `selectedFile` instead of trying to mutate the input element.

For a complete interface, also handle image load/decode errors (`preview.onerror`), focus styles for the drop target, and a visible error state. Drag-and-drop alone is not keyboard accessible; include a button or file picker users can operate without a pointer.

## Connect the selected file to OCR

```js
import { createWorker } from 'tesseract.js';

button.addEventListener('click', async () => {
  if (!selectedFile) {
    status.textContent = 'Choose an image first.';
    return;
  }

  button.disabled = true;
  status.textContent = 'Preparing OCR…';
  let worker;
  try {
    worker = await createWorker('eng');
    const { data } = await worker.recognize(selectedFile);
    output.textContent = data.text || '(No readable text detected.)';
    status.textContent = 'Finished. Review the extracted text.';
  } catch (error) {
    console.error(error);
    status.textContent = 'Could not process this image. Try another file.';
  } finally {
    if (worker) await worker.terminate();
    button.disabled = false;
  }
});
```

This creates a fresh worker each time. For frequent use, keep one worker owned by the OCR page and reuse it; terminate it when the page or session is finished. Do not write OCR text with `innerHTML`. Keep the source image available so a person can compare and correct the text.

## Important file-handling limits

Client-side validation improves the experience but cannot secure a server upload. If you later upload images, enforce size/type limits server-side and decode files safely. File names are user-controlled; do not use them as trusted paths. Large dimensions may consume substantial memory even when the file is compressed.

## Exercises

1. Why keep a file picker when you provide drag-and-drop?
2. When should an object URL be revoked?
3. Why does `accept="image/png"` not prove the selected file is a valid PNG?
4. Which API should display OCR text literally: `textContent` or `innerHTML`?

### Answers

1. The picker supports keyboard, touch, assistive technology, and users who prefer the standard control. Drag/drop is an enhancement.
2. When the preview is replaced and when the page/component no longer needs the URL, to release browser resources.
3. It is a user-interface hint and file metadata can be misleading; the file still needs validation/decoding, and server-side uploads need independent checks.
4. `textContent`.

## Challenge: make a complete intake flow

Implement a picker and a drop zone that both call `acceptImage`. Add an OCR button that stays disabled until a valid file is selected, displays progress or a status, and lets a user retry after an error.

### One solution outline

Use `selectedFile` as the single source of truth. Set `button.disabled = !selectedFile` after selection. On click, disable the button during work, await worker creation and `recognize`, display text using `textContent`, and restore the button in `finally`. In `catch`, retain the selected file and show a short retry message. Revoke preview object URLs when changing files and on cleanup.

## Key takeaways

- A file picker is the accessible baseline; drag-and-drop is an enhancement.
- Validate file presence, type, and size before creating a worker.
- Revoke object URLs and release workers during cleanup.
- Render OCR results as text and keep the original image available for review.

## References

- [MDN: Using files from web applications](https://developer.mozilla.org/en-US/docs/Web/API/File_API/Using_files_from_web_applications)
- [MDN: `URL.createObjectURL`](https://developer.mozilla.org/en-US/docs/Web/API/URL/createObjectURL_static)
- [Tesseract.js supported image formats](https://github.com/naptha/tesseract.js/blob/master/docs/image-format.md)
