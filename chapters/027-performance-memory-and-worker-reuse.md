# Chapter 027: Performance, Memory, and Worker Reuse

## Goals

Measure worker startup separately from recognition, reduce unnecessary work, and design around image and model memory costs.

## Startup time and job time are different

First use can include worker startup, WebAssembly engine loading, language-data downloads, and cache work. Recognition then spends time decoding and analyzing an image. If you measure the whole flow as one number, you cannot tell whether a slow result came from cold startup or the image itself.

```js
const startupStart = performance.now();
const worker = await createWorker('eng');
const startupMs = performance.now() - startupStart;

try {
  const jobStart = performance.now();
  const { data } = await worker.recognize(image);
  const recognitionMs = performance.now() - jobStart;
  console.log({ startupMs, recognitionMs, characters: data.text.length });
} finally {
  await worker.terminate();
}
```

Use repeated trials and report cold and warm conditions separately. Do not benchmark only one tiny image on a fast developer laptop and assume the same experience on mobile hardware.

## Reuse workers

Worker setup is relatively expensive compared with invoking another job on an already initialized worker. For a batch or a scanning session, create a worker once, reuse it for sequential images with the same language/settings, and terminate it when the session ends. This reduces repeated initialization and often improves throughput.

Reusing a worker keeps resources alive longer, so choose a clear lifetime. An idle worker on a page that remains open indefinitely uses memory. Close it when the OCR tool closes or the user ends the session.

## Reduce avoidable work

- Load only the languages you need.
- Request only output formats the interface uses.
- Avoid base64 conversion and duplicate canvas copies where direct inputs work.
- Crop irrelevant areas if doing so preserves needed text.
- Limit image dimensions and PDF render scale to what your text needs.
- Avoid recognizing the same unchanged image multiple times.
- Keep concurrency small and bounded on phones or small servers.

Do not reduce resolution so far that OCR accuracy collapses. Measure accuracy and latency together; a fast but unusable result is not an improvement.

## Memory grows with decoded pixels

An image's compressed byte size does not tell the whole memory story. A 4000-by-3000 RGBA canvas alone can require roughly `4000 * 3000 * 4` bytes, before accounting for source buffers, engine memory, outputs, and browser overhead. Multiple copies of a full-page canvas multiply this cost. Process large documents page-by-page and release temporary canvases and object URLs when done.

## Profile on representative devices

Record at least:

- cold worker startup time;
- warm recognition time per representative image size;
- number of languages and optional outputs requested;
- browser/device or server instance;
- accuracy/error observations;
- peak memory or stability symptoms over repeated jobs.

The v7 upstream release reports performance improvements over v6 in some use cases, but do not assume a fixed speedup for every workload. Benchmark the version and devices you deploy.

## Exercises

1. Why time worker startup separately from each recognition job?
2. What is one performance benefit and one cost of keeping a worker alive?
3. Estimate raw RGBA memory for a 1000 by 1000 canvas.
4. Why can disabling structured output help a text-only screen?

### Answers

1. Startup includes loading engine/language assets; recognition time measures image processing. Separating them reveals where optimization is useful.
2. Benefit: avoids repeated setup and may speed later jobs. Cost: the worker retains resources while idle.
3. About `1000 * 1000 * 4 = 4,000,000` bytes, roughly 4 MB decimal for that pixel buffer alone, not counting other memory.
4. It avoids creating/storing output the screen never uses, reducing processing and result memory.

## Challenge: create a small benchmark table

Benchmark a cold run and three warm jobs using one worker. Record input dimensions, language count, requested output flags, startup time, each job time, and whether the text was acceptable. Explain why timing alone is not a quality measure.

### Example answer

```text
Cold startup: 2.8 s; language: eng
Input 1 (1200x800): 1.1 s, acceptable
Input 2 (1200x800): 0.9 s, acceptable
Input 3 (4000x3000): 6.7 s, missed faint footer
Outputs: text only
Conclusion: large-image processing is slower; investigate a targeted crop, but verify accuracy before reducing resolution.
```

Use your device's measurements; the values above are illustrative only.

## Key takeaways

- Separate startup time from recognition time and test cold/warm behavior.
- Reuse workers within a clear session lifetime.
- Image pixel count, languages, copies, and output formats affect resource use.
- Measure latency and accuracy on representative hardware together.

## References

- [Tesseract.js workers and schedulers](https://github.com/naptha/tesseract.js/blob/master/docs/workers_vs_schedulers.md)
- [Tesseract.js release notes](https://github.com/naptha/tesseract.js/releases)
