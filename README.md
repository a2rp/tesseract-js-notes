# Tesseract.js Notes

A beginner-friendly, hands-on guide to optical character recognition (OCR) with Tesseract.js. The course moves from image and OCR fundamentals to practical browser and Node.js applications, with working examples, exercises, challenges, and answers in every chapter.

## Who this course is for

This guide is for JavaScript learners who want to read text from images. You should be comfortable opening a terminal, reading basic JavaScript, and using `npm`. You do not need prior OCR or machine-learning experience. Chapters introduce unfamiliar terms before using them.

## What you will learn

- Explain what OCR can and cannot do, and prepare images that are easier to read.
- Install Tesseract.js and create, reuse, and clean up OCR workers.
- Recognize text from browser files, image elements, canvas, and Node.js inputs.
- Work with language data, progress events, confidence values, text, and structured output.
- Build responsive interfaces and batch workflows without freezing the page or wasting memory.
- Test, troubleshoot, secure, and deploy OCR features responsibly.

## How to use the notes

Read chapters in order the first time. Run code in a small scratch project and compare your output with the explanation. Exercises, challenges, and their answers are kept together so you can try a task before revealing its solution. Start with a copy of your own sample image; avoid uploading sensitive documents to services you do not control.

The examples target the current Tesseract.js v7 API unless a chapter clearly labels a version difference. Pin the package version in a real project, check the official documentation before upgrading, and verify Node.js and browser compatibility for your deployment target. Tesseract.js wraps the Tesseract OCR engine through WebAssembly; it does not itself extract text from PDF files. A PDF workflow must first render pages to images using a separate PDF library.

## Course contents and progress

All **40 of 40 chapters are complete**. Every chapter includes beginner-friendly explanations, examples, exercises, challenges, and answers.

| # | Chapter | Status |
|---|---|---|
| 001 | [Introduction to OCR and Tesseract.js](chapters/001-introduction-to-ocr-and-tesseract-js.md) | Complete |
| 002 | [How OCR works: images, text, and confidence](chapters/002-how-ocr-works-images-text-and-confidence.md) | Complete |
| 003 | [What Tesseract.js is and when to use it](chapters/003-what-tesseract-js-is-and-when-to-use-it.md) | Complete |
| 004 | [Prerequisites: JavaScript and project basics](chapters/004-prerequisites-javascript-and-project-basics.md) | Complete |
| 005 | [Installation and project setup](chapters/005-installation-and-project-setup.md) | Complete |
| 006 | [Your first OCR program](chapters/006-first-ocr-program.md) | Complete |
| 007 | [Understanding workers and their lifecycle](chapters/007-understanding-workers-and-their-lifecycle.md) | Complete |
| 008 | [The recognize API and its results](chapters/008-recognize-api-and-recognition-results.md) | Complete |
| 009 | [Supported image inputs and file handling](chapters/009-supported-image-inputs-and-file-handling.md) | Complete |
| 010 | [Language data and language codes](chapters/010-language-data-and-language-codes.md) | Complete |
| 011 | [Recognizing multiple languages](chapters/011-recognizing-multiple-languages.md) | Complete |
| 012 | [Progress, logging, and status events](chapters/012-progress-logging-and-status-events.md) | Complete |
| 013 | [Error handling and recovery](chapters/013-error-handling-and-recovery.md) | Complete |
| 014 | [Recognition options and page segmentation](chapters/014-recognition-options-and-page-segmentation.md) | Complete |
| 015 | [Reading plain text and confidence scores](chapters/015-reading-plain-text-and-confidence-scores.md) | Complete |
| 016 | [Structured output: words, lines, and blocks](chapters/016-structured-output-words-lines-and-blocks.md) | Complete |
| 017 | [hOCR, TSV, and other output formats](chapters/017-hocr-tsv-and-other-output-formats.md) | Complete |
| 018 | [Image preprocessing for better OCR](chapters/018-image-preprocessing-for-better-ocr.md) | Complete |
| 019 | [Rotation, skew, and page layout](chapters/019-rotation-skew-and-page-layout.md) | Complete |
| 020 | [Browser file upload and drag and drop](chapters/020-browser-file-upload-and-drag-and-drop.md) | Complete |
| 021 | [Camera capture and live image workflows](chapters/021-camera-capture-and-live-image-workflows.md) | Complete |
| 022 | [Using Tesseract.js in Node.js](chapters/022-using-tesseract-js-in-nodejs.md) | Complete |
| 023 | [Using Tesseract.js in modern frontend frameworks](chapters/023-using-tesseract-js-in-modern-frontend-frameworks.md) | Complete |
| 024 | [Workers, language data, and asset paths](chapters/024-workers-language-data-and-asset-paths.md) | Complete |
| 025 | [Build tools, TypeScript, and module configuration](chapters/025-build-tools-typescript-and-module-configuration.md) | Complete |
| 026 | [PDF-to-image workflows and PDF.js](chapters/026-pdf-to-image-workflows-and-pdfjs.md) | Complete |
| 027 | [Performance, memory, and worker reuse](chapters/027-performance-memory-and-worker-reuse.md) | Complete |
| 028 | [Queues, concurrency, and batch processing](chapters/028-queues-concurrency-and-batch-processing.md) | Complete |
| 029 | [Caching and avoiding duplicate work](chapters/029-caching-and-avoiding-duplicate-work.md) | Complete |
| 030 | [Accessibility, user feedback, and responsive UI](chapters/030-accessibility-user-feedback-and-responsive-ui.md) | Complete |
| 031 | [Security, privacy, and untrusted files](chapters/031-security-privacy-and-untrusted-files.md) | Complete |
| 032 | [Testing, mocking, and quality checks](chapters/032-testing-mocking-and-quality-checks.md) | Complete |
| 033 | [Debugging common problems](chapters/033-debugging-common-problems.md) | Complete |
| 034 | [Deployment and production readiness](chapters/034-deployment-and-production-readiness.md) | Complete |
| 035 | [Build an image-to-text web app](chapters/035-building-an-image-to-text-web-app.md) | Complete |
| 036 | [Build a batch document reader](chapters/036-building-a-batch-document-reader.md) | Complete |
| 037 | [Capstone: document OCR workflow](chapters/037-capstone-document-ocr-workflow.md) | Complete |
| 038 | [Best practices and design tradeoffs](chapters/038-best-practices-and-design-tradeoffs.md) | Complete |
| 039 | [Glossary and API quick reference](chapters/039-glossary-and-api-quick-reference.md) | Complete |
| 040 | [Further learning and official resources](chapters/040-further-learning-and-official-resources.md) | Complete |

## Setup at a glance

For a bundled JavaScript project, install the package with `npm install tesseract.js`. A minimal module example is:

```js
import { createWorker } from 'tesseract.js';

const worker = await createWorker('eng');
try {
  const { data } = await worker.recognize('./sample.png');
  console.log(data.text);
} finally {
  await worker.terminate();
}
```

This is an asynchronous operation: worker startup may download or load WebAssembly and language data, so a real interface should show progress and handle errors. For many images, reuse one worker and terminate it once when the batch is done. Check the chapter examples for browser bundlers, Node.js, input validation, and more complete cleanup patterns.

## Project limitations

OCR guesses text from pixels; it does not understand whether a document is truthful or legally meaningful. Accuracy depends on image quality, layout, font, language data, and recognition settings. Always let users review extracted text when mistakes matter. Tesseract.js does not directly parse PDF files, and OCR output should not be treated as a substitute for source documents or human verification.

## Official references

- [Tesseract.js project and installation guide](https://github.com/naptha/tesseract.js)
- [Tesseract.js API reference](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Workers vs. schedulers](https://github.com/naptha/tesseract.js/blob/master/docs/workers_vs_schedulers.md)
- [Supported image formats](https://github.com/naptha/tesseract.js/blob/master/docs/image-format.md)
- [Tesseract OCR engine](https://github.com/tesseract-ocr/tesseract)

## License

These learning notes are available under the MIT License. See [LICENSE](LICENSE).
