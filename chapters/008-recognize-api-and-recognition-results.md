# Chapter 008: The `recognize` API and Its Results

## Goals

Understand `worker.recognize`, pass an input and optional settings, and safely read the returned result object.

## The core call

After a worker is ready, the most common operation is:

```js
const result = await worker.recognize(image);
console.log(result.data.text);
```

`recognize` returns a promise. The returned object has a `data` property with the outputs requested for that job. By default, modern versions return plain `text`; optional formats such as blocks, hOCR, and TSV need to be requested. Do not assume every result property is populated.

The method's general shape is:

```js
worker.recognize(image, options, output, jobId)
```

- `image`: a supported image-like input.
- `options`: recognition options such as a crop rectangle or rotation settings.
- `output`: flags specifying which output formats the result should contain.
- `jobId`: an optional identifier useful for distinguishing jobs in logs/schedulers.

For simple tasks, omit the optional arguments. Add only what the task needs.

## Read and normalize the text

OCR text may include leading/trailing whitespace or line breaks. Keep the original when it matters, and create a normalized copy only for a specific downstream purpose:

```js
const { data } = await worker.recognize(image);
const rawText = data.text;
const displayText = rawText.trim();

console.log({ rawText, displayText });
```

Do not aggressively remove line breaks if the layout is meaningful. A receipt parser might normalize spaces for searching, while a document preview should preserve paragraphs. Normalization is a product decision, not an automatic OCR correction.

## Recognize only a region

If the important text lies inside a known part of a large image, ask the engine to process a rectangle:

```js
const { data } = await worker.recognize(image, {
  rectangle: { left: 120, top: 80, width: 700, height: 240 },
});
console.log(data.text);
```

Coordinates are pixel coordinates in the input image: `left` and `top` mark the rectangle's starting point. Keep the rectangle inside the image bounds. Cropping can reduce distractions and processing work, but a rectangle that cuts letters in half can make recognition worse. Compare a crop against the full image using the same sample.

## Request optional output

When you need layout or coordinates, request the output explicitly:

```js
const { data } = await worker.recognize(
  image,
  {},
  { blocks: true, tsv: true }
);

console.log(data.text);
console.log(data.blocks);
console.log(data.tsv);
```

The output flags are independent of the recognition options. In Tesseract.js v6 and later, non-text output formats are disabled by default, so `data.blocks` or `data.tsv` may be absent if they were not requested. The exact structure of `blocks` has changed between major versions; consult the API reference and types for the installed version before depending on every nested field.

## Empty text and rejected promises

No detected text can be a normal result. It is different from a rejected promise. An empty result may mean the image is blank, the text is too small, or the input contains no recognizable characters. A rejected promise suggests an operational problem such as invalid input or worker failure. Handle both:

```js
try {
  const { data } = await worker.recognize(image);
  if (!data.text.trim()) {
    console.log('No readable text detected.');
  } else {
    console.log(data.text);
  }
} catch (error) {
  console.error('Recognition operation failed:', error);
}
```

The catch handles the exceptional path; the empty string is handled in the normal path.

## Keep output minimal

Extra output formats can increase memory use and result size. Request only what the interface needs. For a copy-and-paste feature, text may be enough. For drawing rectangles around recognized words, request structured output and render it carefully. For exporting hOCR/TSV, explain to users what the format contains.

## Exercises

1. What property holds the plain recognized text in the result?
2. Where do you set a rectangle crop: `options` or `output`?
3. Why might `data.tsv` be missing even when the text is present?
4. Is empty text necessarily an exception?

### Answers

1. `result.data.text`.
2. In the second argument, the recognition `options`, for example `{ rectangle: { left, top, width, height } }`.
3. TSV is an optional output format and must be requested in the `output` argument, such as `{ tsv: true }`.
4. No. Empty text can be a valid result when no readable text was detected. Handle it separately from a thrown/rejected error.

## Challenge: recognize a cropped region and report the outcome

Write a helper that accepts `worker`, `image`, and a rectangle. It returns an object with `text` and `hasText` so the caller can show a useful state.

### One solution

```js
async function readRegion(worker, image, rectangle) {
  const { data } = await worker.recognize(image, { rectangle });
  const text = data.text.trim();
  return { text, hasText: text.length > 0 };
}

const result = await readRegion(worker, image, {
  left: 120, top: 80, width: 700, height: 240,
});
console.log(result.hasText ? result.text : 'No text found in that area.');
```

The rectangle must be chosen for the dimensions of the actual input image. Add bounds validation in an application that accepts arbitrary coordinates.

## Key takeaways

- `worker.recognize` is asynchronous and returns output under `result.data`.
- Cropping is an option; extra formats are requested separately.
- Empty text is a normal outcome, while a rejected promise is an operational error.
- Request only needed output formats and check the installed version's result structure.

## References

- [Tesseract.js API: `worker.recognize`](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract.js v6 changes and output defaults](https://github.com/naptha/tesseract.js/releases)
