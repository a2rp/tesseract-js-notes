# Chapter 034: Deployment and Production Readiness

## Goals

Prepare an OCR application for real users by checking assets, runtime compatibility, limits, errors, privacy, and monitoring.

## Pin and document your runtime

Record the Tesseract.js version, Node.js/browser support, language data source, and build tool. Keep a lockfile. Test upgrades against a representative fixture set, because runtime behavior, default outputs, asset URLs, and performance can change between major releases. Use current, supported Node.js/browser versions rather than relying on an old development machine.

## Verify production assets

Run a production build and serve it under the same path and headers as deployment. Confirm worker scripts, WebAssembly core files, and language data resolve successfully. Check Content Security Policy, HTTPS, MIME types, CORS where applicable, and app base paths. If hosting local assets, keep them version-compatible and use a cache strategy that changes when assets change.

## Define resource limits

Set explicit maximums for:

- upload bytes and decoded image dimensions;
- PDF page count and render scale;
- batch size and queue length;
- worker count and simultaneous OCR jobs;
- processing time and stored results.

Choose limits from real measurements on the smallest supported device or server tier. A default of “unlimited” invites browser freezes, memory exhaustion, or expensive request spikes.

## Build reliability into the workflow

- Reuse workers within a bounded session and terminate them on cleanup.
- Catch setup and recognition errors separately where messages differ.
- Preserve the selected file and user edits when a retry is offered.
- Treat empty text as a normal result and expose a helpful state.
- Let users review and correct output before consequential actions.
- Keep batch jobs traceable to their page/file without logging private text.

## Privacy and operational monitoring

Document where images, OCR text, and OCR assets travel. Minimize logs and retention. Monitor worker startup failures, asset 404s, queue delay, duration, failure rate, and memory/CPU symptoms. Prefer aggregate metrics and request IDs over storing document text. Alert on system health, not on the contents of user documents.

## Rollout plan

1. Test with representative and difficult images.
2. Test offline/restricted-network behavior if promised.
3. Run keyboard and assistive-technology checks.
4. Test production build and mobile performance.
5. Launch to a small group and observe errors/latency without collecting sensitive OCR content.
6. Expand only after failures and support paths are understood.

## Production checklist

```text
[ ] Package/runtime versions pinned and documented
[ ] Worker/core/language assets load from the production URL
[ ] File, dimension, page, batch, and concurrency limits enforced
[ ] Worker and temporary image cleanup tested
[ ] Empty output, user correction, and retry states implemented
[ ] OCR text displayed safely and protected as sensitive data
[ ] Real fixture tests and production smoke test pass
[ ] Accessibility and mobile responsiveness checked
[ ] Monitoring avoids logging private image/text content
```

## Exercises

1. Why test with the smallest supported device rather than only a developer workstation?
2. Which runtime assets must be checked in production?
3. Name two metrics useful for monitoring without logging document text.
4. What should users do with OCR output before an important action?

### Answers

1. Smaller devices often have less CPU and memory and expose performance problems that a workstation hides.
2. Worker scripts, WebAssembly core files, and selected language data (plus any other configured assets).
3. Worker startup failure rate, asset 404 count, queue wait, processing duration, or error rate.
4. Review and correct it against the original image; validate important fields before use.

## Challenge: create a release gate

Choose five checks that must pass before deploying your OCR application. Include at least one real-image accuracy check, one asset-loading check, and one privacy/resource check.

### Example answer

```text
1. Known fixture text matches expected important fields.
2. Production URL loads worker/core/language data with no 404/CORS errors.
3. Maximum-size image completes within memory/time budget on supported phone.
4. Worker terminates after navigation and retry paths.
5. Logs contain no image bytes or recognized personal data.
```

## Key takeaways

- Production readiness includes assets, limits, privacy, accessibility, and operational monitoring.
- Pin versions and run real production smoke tests after upgrades.
- Enforce bounded sizes, queues, and workers.
- OCR output must remain reviewable and should not silently drive high-impact decisions.

## References

- [Tesseract.js official README](https://github.com/naptha/tesseract.js)
- [Tesseract.js local installation](https://github.com/naptha/tesseract.js/blob/master/docs/local-installation.md)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
