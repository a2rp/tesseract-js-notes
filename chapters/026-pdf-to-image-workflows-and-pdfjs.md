# Chapter 026: PDF-to-Image Workflows and PDF.js

## Goals

Understand why a PDF needs a separate rendering/extraction step, render pages to canvases with PDF.js, and send those canvases to Tesseract.js only when OCR is needed.

## Tesseract.js does not parse PDF input

Tesseract.js recognizes supported image inputs. A PDF is a document container that may contain selectable text, scanned page images, or both. Do not pass a PDF file to `worker.recognize` and expect a complete PDF parser.

Choose the right path:

1. If the PDF contains selectable text, use a PDF text-extraction API. This is usually more accurate and faster than OCR.
2. If pages are scanned images, render each page to a canvas using a PDF library such as PDF.js, then pass the canvas to Tesseract.js.
3. If some pages contain text and others are scans, build a mixed workflow and validate each page's result.

## Install PDF.js separately

```sh
npm install pdfjs-dist tesseract.js
```

PDF.js has its own worker script and version-specific bundler instructions. The following example uses Vite's URL import syntax for the PDF.js worker; other bundlers may need a different setup. Keep the PDF.js display library and worker from the same package version.

```js
import * as pdfjsLib from 'pdfjs-dist';
import pdfWorkerUrl from 'pdfjs-dist/build/pdf.worker.min.mjs?url';
import { createWorker } from 'tesseract.js';

pdfjsLib.GlobalWorkerOptions.workerSrc = pdfWorkerUrl;
```

Check the current PDF.js getting-started guide for your build tool. If the PDF worker fails to load, fix its runtime URL rather than disabling the worker.

## Render one PDF page and OCR it

```js
async function renderPdfPageToCanvas(file, pageNumber, canvas) {
  const bytes = new Uint8Array(await file.arrayBuffer());
  const loadingTask = pdfjsLib.getDocument({ data: bytes });
  const pdf = await loadingTask.promise;
  try {
    if (pageNumber < 1 || pageNumber > pdf.numPages) {
      throw new RangeError('Page number is outside the document.');
    }

    const page = await pdf.getPage(pageNumber);
    const viewport = page.getViewport({ scale: 1.5 });
    const context = canvas.getContext('2d');
    if (!context) throw new Error('Canvas is not available.');
    canvas.width = Math.floor(viewport.width);
    canvas.height = Math.floor(viewport.height);

    await page.render({ canvasContext: context, viewport }).promise;
    return canvas;
  } finally {
    await pdf.destroy();
  }
}

const canvas = document.querySelector('#page-canvas');
const pageImage = await renderPdfPageToCanvas(pdfFile, 1, canvas);
const { data } = await ocrWorker.recognize(pageImage);
console.log(data.text);
```

This shows the processing stages, but production code should destroy the PDF document in a `finally` block so a render failure does not skip cleanup. It should also validate file size and page count before rendering, and use a scale appropriate for OCR and memory limits. Larger render scale can preserve small print but creates a larger canvas.

## Text PDFs do not always need OCR

PDF.js can extract a text layer from many PDFs. If the text layer is complete and correct, use it instead of rendering every page to pixels. Scanned PDFs often have no usable text layer. A robust application can inspect the text layer and offer OCR as a fallback, but test mixed documents, hidden/incorrect text layers, and unusual encodings.

## Process pages sequentially

For a multi-page scanned PDF, render one page at a time into a reusable canvas, run OCR, save the result, then render the next page. This limits peak memory compared with retaining all page canvases. Reuse one Tesseract.js worker for the sequence and one canvas if practical. Add a maximum page count and a cancellation/stop control for large documents.

```js
for (let pageNumber = 1; pageNumber <= pdf.numPages; pageNumber += 1) {
  const page = await pdf.getPage(pageNumber);
  // Render this page, recognize the canvas, store its text, then continue.
}
```

Add page labels to the output so users can trace text back to the original. Keep the PDF available for review; OCR text alone loses visual context.

## Security and privacy

PDFs can be large, malformed, or contain private information. Validate limits, use current dependencies, process only documents you are authorized to handle, and define retention. Browser-side processing can keep the file on device, but remote assets and telemetry still need privacy review.

## Exercises

1. What should you try first when a PDF has selectable text?
2. What are the two steps before Tesseract.js can recognize a scanned PDF page?
3. Why render one page at a time for a large document?
4. Why must the PDF.js worker match the installed PDF.js version?

### Answers

1. Extract the existing text layer with a PDF text-extraction API; avoid OCR if the text is usable.
2. Render the page to an image/canvas, then pass that image-like canvas to `worker.recognize`.
3. It limits memory use from decoded page canvases and gives the application a chance to report progress or stop.
4. The worker communicates with the display library and can be incompatible if versions differ, causing load or runtime failures.

## Challenge: OCR one scanned PDF page safely

Build a function that validates the page number, renders a page to canvas, recognizes that canvas with an existing OCR worker, and ensures the PDF document is destroyed even if rendering fails.

### One solution outline

Create the PDF loading task, await its document, then put page lookup, rendering, and recognition inside `try`. In `finally`, call `await pdf.destroy()`. Keep the Tesseract worker outside this function if it processes multiple pages, and let its owner terminate it after the document workflow finishes. Do not confuse `pdf.destroy()` with `worker.terminate()`; these are different resources from two different libraries.

## Key takeaways

- Tesseract.js processes images; PDF input requires a separate text-extraction or rendering step.
- Prefer a PDF's usable text layer over OCR.
- For scanned pages, render to canvas and process pages sequentially to control memory.
- Manage both PDF.js and Tesseract.js workers/resources and test compatible asset versions.

## References

- [PDF.js official examples and rendering walkthrough](https://github.com/mozilla/pdf.js/tree/master/examples)
- [PDF.js getting started](https://github.com/mozilla/pdf.js/blob/master/docs/contents/getting_started/index.md)
- [Tesseract.js project scope and API](https://github.com/naptha/tesseract.js)
