# Chapter 003: What Tesseract.js Is and When to Use It

## Goals

By the end, you can describe Tesseract.js's role in an application, choose between browser and server execution, and recognize requests that need a different tool.

## A library, an OCR engine, and a model

It helps to separate three ideas:

- **Tesseract OCR** is the OCR engine that analyzes image content.
- **Tesseract.js** is a JavaScript interface that makes this engine usable from browser and Node.js projects through WebAssembly and worker APIs.
- **Language data** supplies trained recognition information for languages, such as English (`eng`) or French (`fra`). It is loaded by the worker and contributes to startup time and memory use.

The app provides an image and the surrounding product behavior: upload controls, progress, text review, storage, and export. Tesseract.js performs recognition, but it does not decide what your product should do with the text.

```text
User chooses image -> your app validates it -> Tesseract.js recognizes it
                   -> your app displays editable text -> user reviews/corrects
```

This separation is useful. If an OCR result is wrong, determine whether the file was wrong, the image was hard to read, the wrong language was loaded, the layout was unusual, or the user interface mishandled the result.

## Good use cases

Tesseract.js can be a good fit when you need an open-source OCR engine in a JavaScript application and the input is a supported image. Examples include:

- extracting a product code from a clear label photo;
- making text in a scanned image searchable;
- reading printed labels in an offline-capable browser workflow after assets are available;
- prototyping a document intake interface that lets a person verify extracted text;
- processing image files in a Node.js batch job.

It is especially useful when you want to keep the application logic in JavaScript and control how OCR assets are hosted. Still test the actual target devices; a low-powered phone behaves differently from a desktop computer.

## When it is not the right answer by itself

Tesseract.js does **not directly read PDF files**. A PDF must be rendered page-by-page to images with a PDF library, then those images can be sent to OCR. If the PDF already contains selectable text, use text extraction rather than OCR; that is usually faster and preserves text more accurately.

It also does not guarantee perfect handwriting recognition, automatically understand a document's business meaning, or validate important facts. If the requirement is semantic extraction—such as “find the total due and distinguish it from the subtotal”—OCR gives you text, but you need additional parsing and validation. If you need a hosted OCR service with vendor support, managed scaling, or specialized document fields, compare commercial services and test them against your privacy and cost requirements.

## Browser or Node.js?

### Browser

Run OCR in the browser when local interaction and user privacy matter, when images are modest in size, and when the device can handle the work. The worker runs asynchronously, but image decoding and memory use still affect responsiveness. Show a progress state and avoid starting many jobs at once.

### Node.js

Run OCR on a server or command-line process when you need centralized batch handling, consistent asset configuration, or integration with existing server workflows. You must plan for CPU use, memory limits, concurrency, upload validation, and retention of sensitive files.

Neither location is automatically “more secure.” Browser-side OCR avoids sending the image to your server only if the image and OCR assets are truly loaded from trustworthy sources and your application does not upload the file elsewhere. Server-side OCR gives the operator more control over processing but requires clear handling and deletion policies.

## Version-aware API habits

The official project evolves. The current upstream release is v7; Node.js v16 or newer is required by the project's current README. API examples in this guide use worker creation and `worker.recognize`, not old patterns that manually call `loadLanguage` and `initialize`. Pin the installed package version and check the official release notes when upgrading. In particular, old tutorials may show different output defaults or lifecycle calls.

Prefer the documented flow:

```js
import { createWorker } from 'tesseract.js';

const worker = await createWorker('eng');
try {
  const { data: { text } } = await worker.recognize('./receipt.png');
  console.log(text);
} finally {
  await worker.terminate();
}
```

The example produces text; it does not validate the receipt or prove that the numbers are correct.

## Decision checklist

Before selecting Tesseract.js, answer these questions:

1. Is the source a supported image, or do I need a separate PDF-to-image step?
2. Which languages and scripts appear in real inputs?
3. Is browser or server processing appropriate for this data and device?
4. How will a person review uncertain results?
5. What is an acceptable response time and accuracy level?
6. Can I test with representative and difficult samples?

If you cannot answer these, build a tiny proof of concept before designing the full product.

## Exercises

1. Choose one scenario: reading a shipping label, extracting paragraphs from a PDF, or identifying the total on a receipt. Which parts can Tesseract.js perform directly, and which require other code/tools?
2. Give one reason to run OCR in a browser and one reason to run it in Node.js.
3. A product requirement says “always return the exact bank account number.” Is OCR alone enough? Explain.
4. A tutorial uses `worker.loadLanguage('eng')` and `worker.initialize('eng')`. What should you do before copying it into a current project?

### Answers

1. A shipping label image can go directly through OCR, followed by app-specific validation. A PDF needs page rendering first. A receipt image can be OCR'd, but finding and validating the total is a separate parsing/business-rule task.
2. Browser: image can remain on device and results appear immediately in the interface. Node.js: centralized processing and batch scheduling may fit an existing server pipeline. Both need performance and privacy planning.
3. No. OCR can confuse characters and cannot guarantee exactness. Show the source image beside extracted text, validate format/checksum where appropriate, and require human confirmation for high-impact use.
4. Check the version and current official API. Modern examples load the language as part of `createWorker`; do not rely on outdated calls without confirming compatibility.

## Challenge: write a tool-fit note

Write a short proposal for an OCR feature you want to build. State the input type, languages, where OCR will run, what the app does after recognition, and how users correct errors.

### Example answer

> The feature reads English product labels from user-selected JPEG/PNG photos in the browser. It validates file type and size, creates one worker, displays progress, and shows editable extracted text next to the original. The user confirms the product code before saving. PDFs are excluded from the first version; the team will add page rendering only if users request it.

## Key takeaways

- Tesseract.js supplies JavaScript access to Tesseract OCR, while your app owns validation and product behavior.
- It works with supported image inputs; PDF parsing and semantic interpretation are separate tasks.
- Browser and Node.js are both possible, with different performance and privacy responsibilities.
- Use current version-aware examples and test on representative images.

## References

- [Tesseract.js official README and scope](https://github.com/naptha/tesseract.js)
- [Tesseract.js release notes](https://github.com/naptha/tesseract.js/releases)
- [Tesseract.js API reference](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
