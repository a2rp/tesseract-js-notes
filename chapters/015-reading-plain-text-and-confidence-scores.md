# Chapter 015: Reading Plain Text and Confidence Scores

## Goals

Read the main text result, preserve useful formatting, and use confidence as a review signal rather than a correctness promise.

## Plain text is the simplest output

For most first applications, `data.text` is the value to display or copy:

```js
const { data } = await worker.recognize(image);
const rawText = data.text;
console.log(rawText);
```

The returned string may contain newlines, leading/trailing whitespace, or spacing that reflects the source page. Do not remove all whitespace unless the next task explicitly needs a normalized form. A reader view should generally preserve paragraphs; a search key may use a normalized copy.

```js
const displayText = rawText;                  // preserve OCR layout
const searchText = rawText.replace(/\s+/g, ' ').trim(); // one-line search copy
```

Keep the source image visible during editing when possible. A user can spot a misread name or amount much faster when the text and pixels can be compared side by side.

## Page-level confidence

Recognition data may include a page-level `confidence` number. Structured output may also contain confidence values for blocks, lines, or words. These numbers can help sort results for review, but they should not be used as a guarantee that text is right. OCR confidence is an engine score, not necessarily a statistically calibrated probability for your specific documents.

```js
const { data } = await worker.recognize(image, {}, { blocks: true });
console.log('Page score:', data.confidence);

for (const block of data.blocks ?? []) {
  console.log(block.confidence, block.text);
}
```

The exact nested object shape can vary across major versions. Inspect the types shipped with the installed package and the current API documentation before depending on deeper fields. Tesseract.js v6 changed `blocks` output structure and made optional output formats opt-in.

## Use confidence as a review aid

Confidence can help a workflow flag text for human checking. For example, a review screen might highlight low-confidence words. Pick any threshold by testing on your own representative set; do not copy a threshold from another application and assume it is universal. Font, image quality, language, and task all affect scores.

Also look at the field's importance. A low-confidence decorative heading may not matter, while a single uncertain digit in a payment amount can matter a great deal. A good review policy combines score, field meaning, and validation rules.

## Accuracy checks using known text

When you already know the expected text, compare it with OCR output. For a beginner project, a manual side-by-side comparison is enough. For a larger dataset, track:

- **Character errors:** substitutions, insertions, and deletions at character level.
- **Word errors:** the same kinds of edits measured on words.
- **Field correctness:** whether important values such as a date or total match after domain validation.

Metrics should be computed against a trusted transcription. Confidence alone is not an accuracy metric. Keep whitespace normalization rules consistent between the expected and recognized text.

## Safe rendering and editing

Recognized text comes from an external image. Render it with `textContent` or a framework's escaped text interpolation, not raw HTML insertion. If the user edits the result, store the corrected text separately from the original OCR output so the app can distinguish the engine's hypothesis from the human-approved version.

## Exercises

1. What property contains plain recognized text?
2. Should an app display raw OCR text as HTML?
3. Does a page confidence score prove every word is correct?
4. Why may an uncertain bank-account digit deserve review even if most page text is high-confidence?

### Answers

1. `data.text`.
2. No. Display it as text, using `textContent` or escaped rendering, because OCR content is untrusted.
3. No. It is a model score, not a guarantee or necessarily a calibrated probability for your document set.
4. The impact of one digit can be high. Review policy should consider field meaning and validation, not only an overall page score.

## Challenge: return reviewable OCR data

Write a helper that returns `text`, a trimmed `hasText` boolean, and a `reviewSuggested` boolean when confidence is below a threshold you pass in. Make the threshold configurable and explain that it must be calibrated for your dataset.

### One solution

```js
async function recognizeForReview(worker, image, reviewThreshold = 75) {
  const { data } = await worker.recognize(image);
  const text = data.text;
  const hasText = text.trim().length > 0;
  const confidence = typeof data.confidence === 'number' ? data.confidence : null;

  return {
    text,
    hasText,
    confidence,
    reviewSuggested: !hasText || confidence === null || confidence < reviewThreshold,
  };
}
```

The value `75` is only a demonstration. Before shipping, choose a policy based on a representative labeled evaluation set and the consequences of mistakes.

## Key takeaways

- `data.text` is the primary plain-text output; preserve layout unless you have a reason to normalize.
- Confidence can prioritize review but cannot guarantee correctness.
- Evaluate OCR with known expected text and task-specific validation.
- Treat recognized text as untrusted input and keep human corrections traceable.

## References

- [Tesseract.js API: recognition results](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract.js v6 changes](https://github.com/naptha/tesseract.js/releases)
