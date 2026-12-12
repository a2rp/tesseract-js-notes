# Chapter 036: Build a Batch Document Reader

## Project goal

Process several images in one session, reuse a worker, report per-file success/failure, and let the user export results after review.

## Choose a predictable design

For a modest browser batch, begin with one worker and process images sequentially. This minimizes memory and makes progress easy to explain. If measurements show that throughput is too low, move to a bounded scheduler as covered in Chapter 028. Do not create an unbounded worker per file.

Add a multiple-file input:

```html
<label for="batch-files">Choose up to 10 images</label>
<input id="batch-files" type="file" multiple accept="image/png,image/jpeg,image/webp">
<button id="process-batch" type="button">Process images</button>
<p id="batch-status" role="status" aria-live="polite"></p>
<ol id="batch-results"></ol>
<button id="download-results" type="button" disabled>Download JSON</button>
```

## Sequential processing example

```js
import { createWorker } from 'tesseract.js';

const input = document.querySelector('#batch-files');
const status = document.querySelector('#batch-status');
const list = document.querySelector('#batch-results');
const downloadButton = document.querySelector('#download-results');
let results = [];
let busy = false;

async function processBatch(files) {
  if (busy) return;
  if (files.length === 0) throw new Error('Choose at least one image.');
  if (files.length > 10) throw new Error('Choose no more than 10 images.');

  busy = true;
  results = [];
  list.replaceChildren();
  downloadButton.disabled = true;
  let worker;

  try {
    worker = await createWorker('eng');
    for (let index = 0; index < files.length; index += 1) {
      const file = files[index];
      status.textContent = `Reading image ${index + 1} of ${files.length}: ${file.name}`;

      try {
        const { data } = await worker.recognize(file);
        const row = { fileName: file.name, ok: true, text: data.text };
        results.push(row);
        const item = document.createElement('li');
        const heading = document.createElement('h2');
        heading.textContent = file.name;
        const previewText = document.createElement('pre');
        previewText.textContent = data.text || '(No readable text detected.)';
        item.append(heading, previewText);
        list.append(item);
      } catch (error) {
        results.push({ fileName: file.name, ok: false, error: error.message });
        const item = document.createElement('li');
        item.textContent = `${file.name}: could not be read.`;
        list.append(item);
      }
    }
  } finally {
    if (worker) await worker.terminate();
    busy = false;
    status.textContent = `Finished ${results.length} of ${files.length} images. Review results before exporting.`;
    downloadButton.disabled = results.length === 0;
  }
}

document.querySelector('#process-batch').addEventListener('click', () => {
  const files = [...(input.files ?? [])];
  processBatch(files).catch((error) => { status.textContent = error.message; });
});
```

The outer `try/finally` handles worker cleanup. The inner `try/catch` handles each file and continues the batch. This example stores recognized text in page memory until the user leaves or clears it; a real app should define retention and clear controls. Add explicit per-file type/size checks before worker creation.

## Export results as JSON

```js
downloadButton.addEventListener('click', () => {
  const blob = new Blob([JSON.stringify(results, null, 2)], {
    type: 'application/json',
  });
  const url = URL.createObjectURL(blob);
  const link = document.createElement('a');
  link.href = url;
  link.download = 'ocr-results.json';
  link.click();
  URL.revokeObjectURL(url);
});
```

For browsers that revoke too quickly, schedule revocation after the download has started. If filenames contain sensitive details, let users choose an export name or omit them. JSON escaping is handled by `JSON.stringify`; do not concatenate raw OCR strings into hand-built JSON.

## Improve the workflow

- Validate every file and report which ones were skipped.
- Let users cancel or stop after the current job if the design supports it.
- Show per-file status and keep failures visible for retry.
- Consider a concurrency limit if the batch grows; show queued/running/completed states.
- Do not retain image files and text longer than necessary.
- Keep exports local and explicit, and warn users to review OCR output.

## Exercises

1. Why start with one worker for a small batch?
2. Why is the per-file `catch` inside the loop?
3. What does `finally` guarantee in the example?
4. Why should results be reviewed before exporting or using them?

### Answers

1. It limits memory and concurrency while keeping the workflow predictable; reuse avoids repeated startup.
2. It records one file's failure and lets the next image continue.
3. A created worker is terminated and the busy state is reset even if a job fails.
4. OCR can misread text, especially important numbers, names, and faint content.

## Challenge: add filtering and retry

Add a validation stage that skips unsupported/oversized files and records a reason. Add a retry button for failed files that reuses a worker and updates only that result row.

### One solution outline

Make `validateFile(file)` return either `{ ok: true }` or `{ ok: false, reason }`. Before OCR, record rejected files without passing them to the worker. Keep each result keyed by a stable in-session ID rather than array index if files can be reordered. On retry, find the failed file, rerun `recognize`, and replace its result. Terminate the worker after the retry session closes.

## Key takeaways

- Start sequentially and reuse one worker for modest batches.
- Isolate per-file errors so a bad image does not discard all results.
- Use a bounded queue for larger work and define cancellation/retention.
- Export structured data safely and remind users to review it.

## References

- [Tesseract.js API](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract.js workers and schedulers](https://github.com/naptha/tesseract.js/blob/master/docs/workers_vs_schedulers.md)
