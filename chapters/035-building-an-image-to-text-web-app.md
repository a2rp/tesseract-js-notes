# Chapter 035: Build an Image-to-Text Web App

## Project goal

Build a small Vite app where a user chooses a text image, sees a preview, runs OCR, and edits/copies the result. The app validates the input, reuses one worker, reports state, and releases temporary resources.

## Create the project

```sh
npm create vite@latest image-to-text -- --template vanilla
cd image-to-text
npm install
npm install tesseract.js
npm run dev
```

The example assumes a current Vite vanilla JavaScript template and a supported Node.js runtime. Follow Vite's prompts and verify the Tesseract.js version in your lockfile.

## Build the page

Replace the body content in `index.html` with:

```html
<main>
  <h1>Image to text</h1>
  <p>Choose a clear image with printed text, then review the result.</p>

  <label for="image-file">Image (PNG, JPEG, or WebP; up to 10 MB)</label>
  <input id="image-file" type="file" accept="image/png,image/jpeg,image/webp">
  <img id="preview" alt="Selected image preview" hidden>
  <button id="recognize" type="button" disabled>Recognize text</button>
  <p id="status" role="status" aria-live="polite">Choose an image to begin.</p>
  <label for="result">Extracted text (review and edit)</label>
  <textarea id="result" rows="12"></textarea>
  <button id="copy" type="button" disabled>Copy text</button>
</main>
<script type="module" src="/src/main.js"></script>
```

Add a little CSS in `src/style.css` so the page is usable on a phone. Keep the preview responsive with `max-width: 100%; height: auto;` and maintain visible focus styles.

## Add the OCR behavior

Replace `src/main.js` with:

```js
import './style.css';
import { createWorker } from 'tesseract.js';

const input = document.querySelector('#image-file');
const preview = document.querySelector('#preview');
const recognizeButton = document.querySelector('#recognize');
const copyButton = document.querySelector('#copy');
const status = document.querySelector('#status');
const result = document.querySelector('#result');

let selectedFile = null;
let previewUrl = null;
let workerPromise = null;
let busy = false;

function validate(file) {
  if (!file) throw new Error('Choose an image first.');
  if (!['image/png', 'image/jpeg', 'image/webp'].includes(file.type)) {
    throw new Error('Choose a PNG, JPEG, or WebP image.');
  }
  if (file.size === 0 || file.size > 10 * 1024 * 1024) {
    throw new Error('Choose a non-empty image no larger than 10 MB.');
  }
  return file;
}

function getWorker() {
  if (!workerPromise) {
    workerPromise = createWorker('eng');
    workerPromise.catch(() => { workerPromise = null; });
  }
  return workerPromise;
}

input.addEventListener('change', () => {
  try {
    selectedFile = validate(input.files?.[0]);
    if (previewUrl) URL.revokeObjectURL(previewUrl);
    previewUrl = URL.createObjectURL(selectedFile);
    preview.src = previewUrl;
    preview.hidden = false;
    result.value = '';
    recognizeButton.disabled = false;
    copyButton.disabled = true;
    status.textContent = `Selected ${selectedFile.name}`;
  } catch (error) {
    selectedFile = null;
    if (previewUrl) URL.revokeObjectURL(previewUrl);
    previewUrl = null;
    preview.removeAttribute('src');
    preview.hidden = true;
    recognizeButton.disabled = true;
    status.textContent = error.message;
  }
});

recognizeButton.addEventListener('click', async () => {
  if (busy || !selectedFile) return;
  busy = true;
  recognizeButton.disabled = true;
  status.textContent = 'Starting OCR…';
  try {
    const worker = await getWorker();
    status.textContent = 'Reading image…';
    const { data } = await worker.recognize(selectedFile);
    result.value = data.text;
    copyButton.disabled = !data.text.trim();
    status.textContent = data.text.trim()
      ? 'Finished. Review the text for mistakes.'
      : 'No readable text found. Try a clearer image.';
  } catch (error) {
    console.error(error);
    status.textContent = 'OCR could not finish. Check the image or connection and retry.';
  } finally {
    busy = false;
    recognizeButton.disabled = !selectedFile;
  }
});

copyButton.addEventListener('click', async () => {
  try {
    await navigator.clipboard.writeText(result.value);
    status.textContent = 'Text copied.';
  } catch (error) {
    status.textContent = 'Copy was blocked. Select the text and copy it manually.';
  }
});

window.addEventListener('pagehide', async () => {
  if (previewUrl) URL.revokeObjectURL(previewUrl);
  const pendingWorker = workerPromise;
  workerPromise = null;
  if (pendingWorker) {
    try { await (await pendingWorker).terminate(); }
    catch { /* Worker startup may have failed; there is nothing to terminate. */ }
  }
});
```

The worker is created lazily on the first request and reused for later images. The first click may take longer while assets load. The code keeps the selected file after an OCR error so the user can retry. Results go into a textarea, which lets the user correct them. The app uses `textContent`-like form rendering rather than treating OCR as HTML.

## Test the project

Try one clear printed image, one blank image, one unsupported file, and one image with blur. Check the browser console and Network panel for asset errors. Then run:

```sh
npm run build
npm run preview
```

Run OCR from the production preview too. If assets fail only in preview, fix the deployment paths before publishing. Do not use private documents as public test fixtures.

## Exercises

1. Why is the worker created lazily?
2. Why does the app reuse it for later images?
3. What happens when OCR returns an empty string?
4. Why does the page preserve text in an editable textarea?

### Answers

1. It avoids loading the engine before the user actually asks to use OCR.
2. Reuse avoids repeating worker/language setup for each image in the same page session.
3. It displays a helpful no-readable-text message and disables Copy rather than treating the result as an exception.
4. OCR can be wrong; users should review and correct the text before copying or using it.

## Challenge: add language selection

Add a dropdown for English, French, and Spanish. Ensure a change of language creates a worker with the new language and terminates the old worker. Explain how you avoid terminating a worker while a recognition job is active.

### One solution outline

Disable language changes while `busy` is true, or queue the change until the active job finishes. Then await and terminate the old worker, clear `workerPromise`, and create a new worker using a fixed mapping (`eng`, `fra`, `spa`). Do not form a trained-data URL from arbitrary user input.

## Key takeaways

- A usable OCR app includes validation, preview, feedback, retry, editable output, and cleanup.
- Create workers lazily and reuse them for a page session.
- Test difficult/empty inputs and the production build.
- Keep OCR text reviewable and safely rendered.

## References

- [Tesseract.js API](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Vite guide](https://vite.dev/guide/)
- [MDN: Clipboard API](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API)
