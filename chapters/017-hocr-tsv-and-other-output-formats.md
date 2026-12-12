# Chapter 017: hOCR, TSV, and Other Output Formats

## Goals

Choose a structured output format, enable it explicitly, and understand its useful fields and handling risks.

## Why request another format?

Plain text is easy to show and copy, but it does not include all layout information. Tesseract.js can return optional formats such as blocks (JavaScript objects), hOCR, TSV, box data, and others. In current versions, text is the default and extra formats must be enabled. Request only the data your feature needs.

```js
const { data } = await worker.recognize(
  image,
  {},
  { hocr: true, tsv: true }
);

console.log(data.text);
console.log(data.hocr);
console.log(data.tsv);
```

The output format is selected in the third argument. If you forget `{ tsv: true }`, `data.tsv` may not be available. Consult the installed version's API for the full list of flags and result types.

## hOCR

hOCR is an HTML-based representation of OCR output that can include recognized text, layout, and bounding-box metadata. It is useful when another tool expects that format or when you need to preserve page-like structure.

```js
const { data } = await worker.recognize(image, {}, { hocr: true });
const hocrString = data.hocr;
```

Treat hOCR as untrusted markup. Do not insert it directly into your page with `innerHTML`. If you need to display it, parse it using a safe, well-reviewed strategy and sanitize according to the application's security requirements. For ordinary previews, displaying `data.text` as text is safer and simpler.

## TSV

TSV means tab-separated values. It can represent hierarchy levels, page/line/word information, confidence, and coordinates in tabular form. It is useful for batch analysis and interoperability with scripts, but remember that TSV is text; fields may contain empty values and need a proper parser.

```js
const { data } = await worker.recognize(image, {}, { tsv: true });
const tsv = data.tsv;
console.log(tsv.split(/\r?\n/).slice(0, 3));
```

Splitting lines is fine for a quick inspection, but do not parse production TSV by naïvely splitting every row on tabs if fields may contain special content. Use the format specification or a parser that understands the actual Tesseract TSV version.

## Box and other formats

The API supports additional outputs such as character box data, UNLV, orientation/script data, and image representations, subject to the installed version and configuration. Their purposes differ:

- **Box data:** character-level positions, useful for certain training or inspection workflows.
- **UNLV:** a legacy text-oriented interchange format.
- **Image outputs:** color, grayscale, or binary processed image variants, useful for debugging preprocessing.
- **PDF output:** an output generated from an image and OCR settings in supported configurations; this does not mean Tesseract.js can read PDF input. Render input PDF pages with a separate library first.

The API may return binary-like arrays for some formats rather than a ready-to-download file. Check the types and examples for your version before deciding how to save or stream them.

## Keep output costs manageable

Extra formats can take memory, processing time, and network/storage space. A preview that only displays text should not request all formats. If users export TSV, generate it for that action rather than storing large structured output indefinitely. Consider the privacy of extracted text and coordinates as part of the retention policy.

## Exercises

1. Which argument enables hOCR and TSV in the example?
2. Why is direct `innerHTML = data.hocr` unsafe?
3. What does TSV add beyond plain text?
4. Does the existence of a PDF output option mean the library directly extracts text from PDF input?

### Answers

1. The third argument to `worker.recognize`, for example `{ hocr: true, tsv: true }`.
2. hOCR is markup derived from untrusted image content and should not be executed as page HTML. Parse/sanitize it safely or display plain text instead.
3. It can include structured hierarchy, coordinates, and confidence information in a tabular representation.
4. No. Input PDF parsing is outside Tesseract.js's direct scope; render PDF pages to images first with another library.

## Challenge: add a TSV export action

Create a function that requests text and TSV, checks whether TSV is present, and returns an object your UI can use. Do not request hOCR if the feature does not need it.

### One solution

```js
async function recognizeWithTsv(worker, image) {
  const { data } = await worker.recognize(image, {}, { tsv: true });
  return {
    text: data.text,
    tsv: typeof data.tsv === 'string' ? data.tsv : null,
  };
}

const result = await recognizeWithTsv(worker, image);
if (result.tsv) {
  downloadTextFile('ocr.tsv', result.tsv, 'text/tab-separated-values');
}
```

`downloadTextFile` is an application helper that you must implement for your environment. Validate export filenames and make sure users understand that OCR output may contain errors.

## Key takeaways

- Optional outputs are requested explicitly and can increase work/memory.
- hOCR contains markup/layout; TSV contains tabular structure and coordinates.
- Treat all generated output as untrusted and parse it with appropriate tools.
- PDF input is separate from optional PDF output.

## References

- [Tesseract.js API: output flags and result data](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract.js type definitions](https://github.com/naptha/tesseract.js/blob/master/src/index.d.ts)
