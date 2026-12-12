# Chapter 006: Your First OCR Program

## Goals

Build a complete first recognition flow, understand what each step does, and see where progress and cleanup belong.

## Start with a known-good image

Choose a small, sharp image with a few lines of printed text. Save it as `sample.png` in your Node project. Using a simple sample helps separate code errors from difficult image quality. Avoid beginning with a full-page photo, handwriting, or a complex table.

## Node.js example

The project needs `tesseract.js` installed and ES module mode enabled. Save this as `read-image.js`:

```js
import { createWorker } from 'tesseract.js';

async function main() {
  let worker;

  try {
    worker = await createWorker('eng', undefined, {
      logger: (message) => {
        // The logger may report statuses such as loading or recognition progress.
        console.log(`${message.status}: ${Math.round(message.progress * 100)}%`);
      },
    });

    const { data } = await worker.recognize('./sample.png');
    console.log('\n--- OCR text ---\n');
    console.log(data.text);
  } finally {
    if (worker) await worker.terminate();
  }
}

main().catch((error) => {
  console.error('OCR failed:', error);
  process.exitCode = 1;
});
```

Run it with:

```sh
node read-image.js
```

`createWorker` accepts language, engine mode, and options; here the second argument is left at its default so the third can contain a logger. This version-aware signature is documented in the official API. If you do not need logging, the simpler call `createWorker('eng')` is enough.

The logger reports worker activity; it does not mean the current image has already completed. `recognize` resolves with an object containing `data`; `data.text` is the plain text. `finally` guarantees that the worker is terminated if recognition rejects after creation.

## Browser example

Add a file input, a button, a status area, and an output area to your page:

```html
<label for="image-file">Choose a printed-text image</label>
<input id="image-file" type="file" accept="image/*">
<button id="read-button" type="button">Read image</button>
<p id="status" role="status" aria-live="polite"></p>
<pre id="result"></pre>
```

With Tesseract.js installed in a module-based browser build, the basic handler can be:

```js
import { createWorker } from 'tesseract.js';

const fileInput = document.querySelector('#image-file');
const button = document.querySelector('#read-button');
const status = document.querySelector('#status');
const output = document.querySelector('#result');

button.addEventListener('click', async () => {
  const file = fileInput.files?.[0];
  if (!file) {
    status.textContent = 'Choose an image first.';
    return;
  }

  button.disabled = true;
  output.textContent = '';
  status.textContent = 'Starting OCR…';
  let worker;

  try {
    worker = await createWorker('eng', undefined, {
      logger: ({ status: step, progress }) => {
        status.textContent = `${step} (${Math.round(progress * 100)}%)`;
      },
    });
    const { data } = await worker.recognize(file);
    output.textContent = data.text || '(No text detected.)';
    status.textContent = 'Recognition finished. Review the text for errors.';
  } catch (error) {
    console.error(error);
    status.textContent = 'Could not read this image. Try another file.';
  } finally {
    if (worker) await worker.terminate();
    button.disabled = false;
  }
});
```

This deliberately creates one worker for one click and terminates it afterward. It is easy to understand but repeats worker startup if the user reads several images. A later lifecycle chapter will improve this by reusing a worker. The button is disabled during processing to prevent accidental duplicate jobs.

## Inspect the result rather than assuming success

An empty string is a valid outcome: the image may have no text, or its text may be too difficult to read. Show a helpful “no text detected” message instead of treating it as an exception. For non-empty results, preserve line breaks in a `<pre>` or use CSS such as `white-space: pre-wrap`. Use `textContent`, not `innerHTML`, when displaying OCR text. Recognized content is untrusted text and should not be interpreted as markup.

## Troubleshooting checklist

- **Import error:** confirm the package is installed in this project and the bundler/module format is configured.
- **Worker setup error:** check console output, runtime compatibility, and worker/core asset loading.
- **Language data error:** check the language code and network or local language-data configuration.
- **Input error:** confirm the file is an image type supported by the current library and that it is not empty or corrupted.
- **Poor text:** inspect resolution, focus, rotation, contrast, and language before changing many options.
- **No text:** check whether the image actually contains visible text; no detected text is not necessarily a thrown error.

## Exercises

1. In the Node example, what does `data.text` contain?
2. Why does the browser disable the button during recognition?
3. Why is `output.textContent = data.text` a safer display choice than assigning OCR text to `innerHTML`?
4. Is empty OCR text always a programming error?

### Answers

1. The plain text that Tesseract.js recognized from the image, including any line breaks it returns.
2. It prevents the user from starting duplicate work while the first job is running. A production UI should also explain that processing is in progress.
3. `textContent` displays the characters literally. `innerHTML` parses strings as markup, which can make untrusted recognized text behave like HTML.
4. No. The image may contain no readable text, or recognition may produce an empty result. Display a useful state and allow the user to retry.

## Challenge: add a clear retry path

Extend the browser example so that after an error it keeps the chosen file, shows a helpful message, and lets the user press the button again. Do not suppress the error in the console during development.

### One solution

The example already retains the input file because it does not clear `fileInput.value`. Its `catch` reports the error in the developer console and writes a concise message to the status area. The `finally` block always re-enables the button, which permits a retry. For an application, add a visible reset action and safe file-size/type checks before recognition.

## Key takeaways

- A full flow creates a worker, recognizes an image, displays `data.text`, and terminates the worker.
- Progress messages can inform users while the first worker and language data load.
- Empty output is a valid result; errors should have a retry-friendly interface.
- Display OCR text as text, and give users a chance to review it.

## References

- [Tesseract.js official examples](https://github.com/naptha/tesseract.js/blob/master/docs/examples.md)
- [Tesseract.js API reference](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
