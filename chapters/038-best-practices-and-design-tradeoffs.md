# Chapter 038: Best Practices and Design Tradeoffs

## Goals

Bring the course together into practical design rules, understand common tradeoffs, and choose an approach based on evidence from your own inputs.

## Start with the smallest useful workflow

Before choosing schedulers, custom models, or advanced preprocessing, build one clear path:

1. validate one image;
2. create a worker with the right language;
3. recognize and display plain text;
4. handle empty/error states;
5. let a person review the result;
6. terminate the worker.

This baseline gives you something real to measure. Add complexity only when a requirement or test demonstrates the need.

## Choose worker reuse or a scheduler

Use one worker when jobs are interactive, small, or memory-constrained. Use a scheduler when there are enough independent jobs to justify a bounded pool and measurements show a useful throughput improvement. In either case, define who owns workers, when they close, how jobs are queued, and how users see progress.

Do not treat `Promise.all` as an architecture. Creating many workers at once may overload the browser/server. Bound concurrency and apply backpressure.

## Choose browser or server deliberately

Browser OCR can keep an image on the device and provide immediate interaction, but device CPU/memory, asset networking, and browser compatibility matter. Server OCR centralizes processing and batch operations but increases upload, privacy, scaling, and storage responsibilities. Decide based on data sensitivity, device capability, service limits, offline requirements, and user experience—not on a slogan that one side is always safer.

## Tune from evidence

Use a representative test collection and expected text. Change one variable at a time: language, crop, scale, segmentation, or threshold. Compare both quality and cost. A transformation that improves one receipt may erase faint text from a scanned letter. Keep source images and track why each preprocessing step exists.

## Design for uncertainty

OCR can be wrong even when it looks confident. Show the original image and extracted text together for important workflows. Allow correction, validate domain fields, and make confirmation explicit. Do not make consequential decisions based on OCR alone. A checksum or date parser catches some malformed values, but does not prove that the source document is authentic.

## Keep resources and data under control

- reuse workers and terminate them at a defined boundary;
- limit image bytes, dimensions, page count, worker count, and queue length;
- request only needed output formats;
- revoke object URLs and release canvases when appropriate;
- avoid logging images or recognized private text;
- set retention and deletion rules for cached or reviewed content.

## Avoid brittle code

Use `worker.recognize` rather than deprecated convenience calls that create/load/destroy a worker for every request. Pin versions and check the API for the installed release. Keep worker configuration, input validation, UI state, and result formatting in understandable boundaries. Avoid undocumented engine parameters until a controlled test demonstrates their value.

## Exercises

1. What is a reasonable first implementation before adding concurrency?
2. Name two factors that should guide the browser-versus-server choice.
3. Why is a high confidence score not enough to approve a payment amount?
4. Why change only one preprocessing setting in an experiment?

### Answers

1. One worker, one validated image, plain text output, clear error/empty states, human review, and cleanup.
2. Data sensitivity, device capabilities, offline needs, performance, hosting costs, and operational requirements are examples.
3. Confidence is not a correctness guarantee, and the consequence of one wrong digit is high. Compare with the source and require validation/confirmation.
4. It lets you attribute an improvement or regression to a specific change instead of guessing which combined change caused it.

## Challenge: review a design proposal

A proposal uploads every image to a server, starts a new worker for each image, stores all output forever, and auto-approves invoices above a confidence threshold. Identify at least four problems and propose safer changes.

### Example answer

Problems include unnecessary upload/privacy exposure, unbounded/repeated worker startup, permanent retention of sensitive text, and treating confidence as proof. Safer design: process locally if it meets requirements or document/control server handling; reuse a bounded pool; define deletion/retention; show source and editable OCR text; validate fields and require explicit human approval for financial actions.

## Key takeaways

- Build a measurable baseline before adding advanced features.
- Choose worker strategy and execution location based on constraints and evidence.
- Preserve user review and domain validation because OCR is probabilistic.
- Bound resource use, version your setup, and minimize sensitive data handling.

## References

- [Tesseract.js API](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract.js workers vs. schedulers](https://github.com/naptha/tesseract.js/blob/master/docs/workers_vs_schedulers.md)
- [Tesseract.js project scope](https://github.com/naptha/tesseract.js)
