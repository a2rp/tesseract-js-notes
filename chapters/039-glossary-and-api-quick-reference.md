# Chapter 039: Glossary and API Quick Reference

## Glossary

| Term | Beginner-friendly meaning |
|---|---|
| OCR | Optical character recognition: guessing text from image pixels. |
| Tesseract | The OCR engine that analyzes text in images. |
| Tesseract.js | JavaScript library that provides browser/Node access to Tesseract through WebAssembly. |
| WebAssembly (WASM) | A compact format that lets compiled code run in supported browsers and runtimes. |
| Worker | Object that runs/manages OCR work away from the main UI thread. |
| Language data | Trained recognition data for a language code such as `eng`. |
| `createWorker` | Asynchronously creates and initializes a worker. |
| `recognize` | Runs OCR on a supported image-like input. |
| `data.text` | Plain text returned from recognition. |
| Confidence | Engine estimate that can help prioritize review; not a correctness guarantee. |
| PSM | Page segmentation mode: assumption about layout such as a line or block. |
| Bounding box | Coordinates that locate a recognized region or word in the source image. |
| hOCR | HTML-like output containing OCR text and layout metadata. |
| TSV | Tab-separated output with structured recognition information. |
| OSD | Orientation and Script Detection; separate from normal OCR output. |
| Scheduler | Queue/pool manager that distributes jobs across workers. |
| `langPath` | Directory from which trained language data is loaded. |
| `corePath` | Directory containing compatible Tesseract.js core builds. |
| Cache | Reuse of assets or application results; these are separate caching layers. |
| Preprocessing | Transforming image pixels before recognition, such as cropping or grayscale. |

## Common API patterns

The snippets assume an ES module with `import { createWorker } from 'tesseract.js';` and a supported image variable named `image`.

### Create a worker, recognize, and close it

```js
const worker = await createWorker('eng');
try {
  const { data } = await worker.recognize(image);
  console.log(data.text);
} finally {
  await worker.terminate();
}
```

### Report initialization/job progress

```js
const worker = await createWorker('eng', undefined, {
  logger: ({ status, progress }) => console.log(status, progress),
});
```

### Request structured blocks

```js
const { data } = await worker.recognize(image, {}, { blocks: true });
console.log(data.blocks);
```

### Recognize with more than one language

```js
const worker = await createWorker(['eng', 'fra']);
```

The exact options and result fields can change between major versions. Keep examples aligned with the package version in your lockfile and consult the current API reference before relying on a field.

## Quick decision guide

- **Need selectable/searchable text already in a PDF?** Extract the PDF text layer first.
- **Scanned PDF page?** Render page to canvas with PDF.js, then OCR the canvas.
- **One image in a browser?** Use a selected `File` and one worker.
- **Repeated images in one session?** Reuse one worker.
- **Large independent batch?** Measure first; use a bounded scheduler if parallelism helps.
- **Need word locations?** Request blocks and inspect bounding boxes.
- **Need only text?** Request only default text output.
- **Need offline support?** Host version-matched worker/core/language assets and test offline.

## Exercises

1. What must be called to release a worker?
2. Which output format should you request for word coordinates?
3. What is the difference between `langPath` and `corePath`?
4. Which library step is needed before OCR on a PDF page?

### Answers

1. `await worker.terminate()` (or terminate the scheduler that owns the worker).
2. Request structured output with `blocks: true`; inspect the result shape for your installed version.
3. `langPath` points to trained language files; `corePath` points to the directory of WebAssembly engine builds.
4. Render the page into a supported image/canvas using a PDF library, unless you can extract a usable text layer directly.

## Challenge: explain the lifecycle in your own words

Write a four-line explanation of an OCR job using these terms: image-like input, language data, worker, result text, cleanup.

### Example answer

> I select an image-like input and choose the language data that matches its text. `createWorker` loads the OCR worker and engine. I await `worker.recognize(image)` and read `result.data.text`, then show the result for review. When the session is done, I call `worker.terminate()` to release resources.

## Key takeaways

- Most OCR flows use `createWorker`, `worker.recognize`, and `worker.terminate`.
- Language data, engine core, and output formats are separate concepts.
- Check the installed version's API and types when result structure matters.

## References

- [Tesseract.js API reference](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract.js type definitions](https://github.com/naptha/tesseract.js/blob/master/src/index.d.ts)
- [Tesseract.js official README](https://github.com/naptha/tesseract.js)
