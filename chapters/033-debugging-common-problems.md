# Chapter 033: Debugging Common Problems

## Goals

Find the stage where OCR failed, use browser/server diagnostics effectively, and distinguish setup problems from recognition-quality problems.

## Debug the pipeline in order

Use this sequence rather than changing many settings at once:

1. **Import:** can the application import `createWorker`?
2. **Worker startup:** does `createWorker` resolve?
3. **Assets:** are worker, core, and language-data requests successful?
4. **Input:** does the file decode and have expected dimensions?
5. **Recognition:** does `worker.recognize` resolve?
6. **Output:** is `data.text` empty or merely inaccurate?
7. **Display:** is the UI rendering the returned string correctly?

Record the package version, runtime/browser, input dimensions, language, and exact failing stage. Do not include private image content in a bug report unless sharing is authorized.

## Common symptoms

| Symptom | First checks |
|---|---|
| `createWorker` rejects | Runtime/version, worker script URL, core asset URL, language code, network/CORS |
| Language file 404 | `langPath`, exact language code/file name, base path, gzip setting |
| Worker MIME/CSP error | Correct worker URL, server MIME, Content Security Policy, bundler output |
| Recognition gives empty text | Input decodes, image contains readable text, resolution/crop/language |
| Output is garbled | Language/script, blur, skew, layout, model availability |
| Works locally but not after deployment | Production base path, copied assets, CORS, CSP, cache, HTTPS |
| Page freezes or memory rises | Duplicate worker creation, oversized image, many canvases, unbounded queue |

Treat the table as a starting checklist. Error messages vary between versions and browsers, so use the request logs and actual runtime details.

## Use the browser developer tools

Open the console for JavaScript errors and the Network panel for worker/core/language requests. Check the final URL, status code, response type, and whether an HTML fallback page was returned instead of an asset. A 200 status alone does not prove the correct resource was served. In the Elements panel, verify that the UI receives and displays the text value.

For Node.js, print a concise stack in development, verify the working directory and file existence, and check whether the process can reach configured asset hosts. Use structured logs with stage and request IDs rather than dumping whole image buffers.

## Temporarily enable useful logging

```js
const worker = await createWorker('eng', undefined, {
  logger: (message) => console.debug('[tesseract]', message),
  errorHandler: (error) => console.error('[tesseract worker]', error),
});
```

Use logs only while debugging and avoid recording document contents. Disable verbose production logs unless you have a specific, privacy-reviewed need. An error callback is not a substitute for awaiting and catching the promises from setup and recognition.

## Separate accuracy problems from execution problems

If `recognize` resolves and returns text, the code may be working even when the output is wrong. Switch to image-quality investigation: compare original pixels, confirm language, test a crop, inspect orientation, and try one segmentation/preprocessing change at a time. If the promise rejects, investigate the runtime, input decode, and assets first.

## Build a minimal reproduction

Reduce the problem to one known image, one language, one worker, and one `recognize` call. Remove framework code and optional output flags if possible. Once the minimal case works, add features back one at a time. A small reproducible example is easier to debug than an entire application with many moving parts.

## Exercises

1. `createWorker` succeeds, `recognize` resolves, but text is poor. Which investigation area should you start with?
2. The app works in development but returns 404s for language data after deployment. Name two likely causes.
3. Why is a 200 response not always proof that a worker asset loaded correctly?
4. What should a minimal reproduction contain?

### Answers

1. Image quality, correct language/script, crop/layout, and recognition settings; this is likely an accuracy issue rather than worker startup.
2. Incorrect production base path or `langPath`, missing copied assets, or a deployment rewrite serving an HTML fallback are likely causes.
3. A server can return an HTML error/fallback page with status 200, while the worker expects JavaScript or trained-data bytes.
4. One known image, one language, one worker, one recognition call, package/runtime versions, and the exact error/output.

## Challenge: write a diagnostic report

For any OCR issue, produce a short report that identifies the stage, runtime/package version, image dimensions and format, language code, relevant asset request status, and expected versus actual behavior. Redact private data.

### Example answer

```text
Stage: worker startup
Runtime: Chrome, production Vite build, tesseract.js 7.x
Language: eng
Image: not yet submitted
Network: core files 200; /app/ocr/lang/eng.traineddata.gz 404
Likely issue: langPath missing deployment base prefix
Expected: worker ready; observed: createWorker rejection before recognition
```

## Key takeaways

- Debug in order: import, worker, assets, input, recognition, output, UI.
- Use console and network tools to inspect actual asset paths and responses.
- Distinguish an execution failure from inaccurate/empty OCR output.
- Reduce problems to one image and one worker before changing options.

## References

- [Tesseract.js FAQ](https://github.com/naptha/tesseract.js/blob/master/docs/faq.md)
- [Tesseract.js local installation](https://github.com/naptha/tesseract.js/blob/master/docs/local-installation.md)
- [Tesseract.js API](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
