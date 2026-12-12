# Chapter 031: Security, Privacy, and Untrusted Files

## Goals

Handle images and OCR text as untrusted data, understand what browser-side processing does and does not guarantee, and make deliberate privacy choices.

## Images are untrusted input

Users may provide files with misleading names or MIME types, huge dimensions, malformed encoding, or content designed to consume resources. Before processing, enforce product limits for file size and decoded dimensions. Decode the image and handle errors. On a server, validate the actual content, use safe libraries, limit memory/time, and keep the OCR worker process appropriately constrained.

The HTML `accept` attribute and `File.type` can improve feedback, but they are not complete server-side security checks. Do not use a supplied filename as a trusted filesystem path. Store uploads under generated identifiers and apply access controls.

## OCR text is untrusted too

OCR can produce arbitrary characters based on the image. Display output as text:

```js
resultElement.textContent = data.text;
```

Avoid `resultElement.innerHTML = data.text`. If the user uploads an image containing markup-like strings, the recognized output should remain inert text. The same applies when exporting to HTML or inserting OCR data into logs, database queries, shell commands, or templates. Use the correct escaping/parameterization for each destination.

hOCR is markup output; do not inject it directly without a safe parsing and sanitization design. Plain text is the safest choice for a basic preview.

## Browser OCR does not automatically mean private OCR

When OCR runs in the browser, the image can remain on the user's device, which may reduce server exposure. But verify the entire data flow:

- Are OCR assets downloaded from a third-party host?
- Does the app upload the image for analytics or error reporting?
- Does it persist the image or text in local storage/IndexedDB?
- Do service workers, crash reports, or logs capture document data?
- Are users told what is processed and retained?

Remote OCR assets are not the same as sending the image to a remote OCR service, but your application should still document network requests. For highly sensitive documents, self-host and review the full deployment/security model.

## Data retention and logs

Recognized text may contain addresses, IDs, health details, account numbers, or business secrets. Collect only what the feature needs, retain it only as long as needed, control access, and offer deletion. Avoid logging images or full OCR text by default. For diagnostics, log stage names, timings, package versions, and non-sensitive request IDs where appropriate.

## Resource abuse and denial of service

Limit compressed file size, decoded width/height, page count, batch size, worker count, and job duration. A small compressed file can decode to a huge canvas. Bound queue length and avoid creating unbounded workers. On a public service, enforce rate limits and isolate OCR work from request handling so one expensive job cannot exhaust the entire app.

Do not assume the browser worker is a security sandbox for arbitrary file content. Workers help keep CPU-heavy work off the UI thread; they do not replace input validation or operational limits.

## Dependency and asset security

Pin dependencies and update them deliberately. Serve worker, WebAssembly core, and language data from trusted, version-matched sources over HTTPS. Review third-party assets and content security policy requirements. Never disable browser security protections to make worker loading succeed.

## Exercises

1. Why is `innerHTML` a poor way to render OCR output?
2. Does browser-side OCR automatically guarantee that an image never leaves the device?
3. Name two limits that can protect a public server from oversized OCR jobs.
4. Why are OCR text logs potentially sensitive?

### Answers

1. OCR text is untrusted and could be interpreted as markup/script if inserted as HTML. Use `textContent` or framework-escaped rendering.
2. No. The app might upload the image, send it to telemetry, or store it remotely. Audit the full data flow and network requests.
3. File size, image width/height, PDF page count, batch size, worker count, queue length, and processing time are examples.
4. Text may contain personal, financial, health, or confidential information that was present in the source image.

## Challenge: write a privacy checklist for an OCR feature

Document where images are processed, what assets are downloaded, what data is stored/logged, how long it is retained, and how users delete it. Include limits on file dimensions, batch size, and concurrency.

### Example answer

```text
Processing: in browser; image is not uploaded by the OCR feature
Assets: version-pinned core and language files served from our domain over HTTPS
Storage: recognized text stays in component state unless user explicitly saves it
Logs: no image or OCR text; only status and anonymized request ID
Limits: 10 MB file, 6000 px maximum dimension, 10 images per batch, 1 active worker on mobile
Deletion: clear button drops app state and revokes temporary object URLs
```

This is a sample policy, not a universal security standard. Adapt it to the actual application, jurisdiction, and data sensitivity.

## Key takeaways

- Validate untrusted files and bound memory, time, and concurrency.
- Render OCR text inertly; do not execute it as HTML or code.
- Browser processing can reduce exposure, but privacy depends on the whole data flow.
- Minimize retention and avoid sensitive text in logs.

## References

- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [MDN: `textContent`](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent)
- [Tesseract.js local installation and assets](https://github.com/naptha/tesseract.js/blob/master/docs/local-installation.md)
