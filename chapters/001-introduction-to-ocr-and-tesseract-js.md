# Chapter 001: Introduction to OCR and Tesseract.js

## Goals

After this chapter, you can explain OCR in plain language, identify a few useful OCR tasks, describe where Tesseract.js fits, and run a first recognition job safely.

## OCR in everyday terms

An image stores colored pixels. A computer can display those pixels, but the words inside a photo are not automatically searchable or selectable. **Optical character recognition (OCR)** is a process that analyzes an image and makes a best-effort guess about the characters and words it sees.

Think of OCR as a careful reader looking at a photographed page. It first needs a clear view of the page, then it decides which marks form letters and which letters form words. A blurry `8` can look like `B`; a shadow can merge two words. OCR returns a hypothesis, not a guarantee.

OCR is useful for turning a scanned receipt into searchable text, reading a label from a product photo, extracting a printed address, or helping a user copy text from an image. It can also support document workflows, but it should not silently make high-impact decisions. If an OCR result affects money, identity, health, or legal rights, require human review and preserve the original image.

## What Tesseract.js does

Tesseract.js is a JavaScript library that lets browser and Node.js programs run the Tesseract OCR engine through WebAssembly. You give it an image-like input, choose language data, and ask a worker to recognize text. The result includes plain text and can include extra output when requested.

It does not magically make every image readable. It does not directly read PDF documents; a PDF page must first be rendered to an image using a separate tool. It also does not verify that the recognized text is true. The official project describes its scope and version requirements in its [README](https://github.com/naptha/tesseract.js).

## The first mental model

```text
image pixels -> Tesseract.js worker -> OCR result -> your application
```

- **Image pixels:** the photo, scan, canvas, or supported file you provide.
- **Worker:** a background execution context that loads the OCR engine and language data. Startup is asynchronous and can take noticeable time.
- **Recognition result:** a JavaScript object. Plain text is available at `result.data.text`.
- **Your application:** displays, stores, searches, or lets the user correct the text.

The worker is reusable. For a sequence of images, create it once, call `recognize` for each image, and terminate it when the work is finished. Creating a new worker for every image repeats setup costs.

## A first minimal example

In a JavaScript project with `tesseract.js` installed, create an ES module file such as `read-image.js`. In this course, package versions are pinned by your project lockfile; check official release notes before changing versions.

```js
import { createWorker } from 'tesseract.js';

const worker = await createWorker('eng');

try {
  const result = await worker.recognize('./sample.png');
  console.log(result.data.text);
} finally {
  await worker.terminate();
}
```

Read it from top to bottom:

1. `createWorker('eng')` asynchronously creates a worker configured with English language data.
2. `recognize(...)` asynchronously analyzes the image. `await` means the next line waits for the promise to settle.
3. `result.data.text` reads the recognized text from the returned result.
4. `finally` runs whether recognition succeeds or fails, so the worker is cleaned up.

This snippet assumes a modern JavaScript runtime that supports top-level `await` in modules. If yours does not, wrap the body in an `async function main() { ... }` and call `main().catch(console.error)`. Browser code must also provide a real `File`, `Blob`, image element, or URL that is accessible to the page.

## What OCR quality depends on

Clear, evenly lit, high-resolution images usually work better than tiny, tilted, noisy, or shadowed images. Printed text is generally easier than handwriting. A language mismatch can make the output nonsensical even when the image looks clear. Page layout matters too: a single line, a paragraph, and a multi-column page are different recognition situations.

If the result is poor, do not immediately add more code. First inspect the original image, crop to the region containing text, improve contrast or scale, choose the correct language, and compare results. Keep a small set of sample images so changes can be evaluated consistently.

## Exercises: try it yourself

1. Find or create a non-sensitive image containing one short, clearly printed English sentence. Predict what OCR might get wrong.
2. Run the example and write down the exact output, including punctuation and line breaks.
3. Make a copy of the image and reduce its size or add blur. Run OCR again and compare.
4. Identify which line guarantees worker cleanup if recognition throws an error.

### Answers

1. Possible mistakes include confusing similar characters (`0` and `O`, `1` and `l`), missing punctuation, or inserting line breaks. Your prediction may differ from the actual result; that comparison is the point.
2. The answer is the output from your own test image. OCR can vary with the image, browser, package version, and language data, so there is no single universal string.
3. The degraded image will often have lower accuracy, but the precise output depends on the particular image. Record the observed difference rather than assuming every run behaves identically.
4. The `finally` block calls `await worker.terminate()` and runs after either success or failure.

## Challenge: make the example easier to reuse

Change the example so a function accepts an image path and returns recognized text. Make sure the worker is still terminated if recognition fails.

### One solution

```js
import { createWorker } from 'tesseract.js';

async function readText(imagePath) {
  const worker = await createWorker('eng');
  try {
    const { data } = await worker.recognize(imagePath);
    return data.text;
  } finally {
    await worker.terminate();
  }
}

const text = await readText('./sample.png');
console.log(text);
```

This version is simple and safe for one image. When processing many images, a later chapter will show why worker reuse is more efficient.

## Key takeaways

- OCR converts image pixels into a best-effort text hypothesis.
- Tesseract.js runs the Tesseract engine from JavaScript through WebAssembly.
- A worker loads asynchronously, can recognize multiple images, and must be terminated.
- Image quality, language, and layout affect accuracy; always review important output.
- Tesseract.js does not directly parse PDFs.

## References

- [Tesseract.js official README and installation](https://github.com/naptha/tesseract.js)
- [Tesseract.js API: createWorker and recognize](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
