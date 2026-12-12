# Chapter 016: Structured Output: Words, Lines, and Blocks

## Goals

Request structured OCR data, understand the hierarchy of recognized text, and use bounding boxes to connect text to image regions.

## When plain text is not enough

`data.text` is convenient for copy-and-paste, but it does not tell your application where each word appeared. Structured output can provide blocks and nested paragraphs, lines, and words with text, confidence, and bounding boxes. Request `blocks: true` in the `output` argument:

```js
const { data } = await worker.recognize(image, {}, { blocks: true });
console.log(data.text);
console.log(data.blocks);
```

In current Tesseract.js releases, optional formats are disabled by default. Without the `blocks` flag, `data.blocks` can be null or absent even though `data.text` is available. Check the installed package's type definitions because block structure has changed in previous major releases.

## A typical hierarchy

The conceptual structure is:

```text
page -> blocks -> paragraphs -> lines -> words -> symbols
```

A block may represent a region. A paragraph groups lines. A line contains words. A word can contain symbols/characters. The engine may omit a level or return empty arrays for some layouts, so defensive code should handle missing values.

```js
const blocks = data.blocks ?? [];
for (const block of blocks) {
  console.log('BLOCK', block.text, block.confidence, block.bbox);
  for (const paragraph of block.paragraphs ?? []) {
    for (const line of paragraph.lines ?? []) {
      for (const word of line.words ?? []) {
        console.log(word.text, word.confidence, word.bbox);
      }
    }
  }
}
```

Use the actual shape from your installed version. Treat this traversal as a learning example, not a permanent contract across every major release.

## Bounding boxes

A bounding box describes where a recognized element sits in the source image. Tesseract.js commonly represents a box with `x0`, `y0`, `x1`, and `y1`: the upper-left and lower-right coordinates. Width is `x1 - x0`, and height is `y1 - y0`.

```js
function boxSize(bbox) {
  return {
    left: bbox.x0,
    top: bbox.y0,
    width: bbox.x1 - bbox.x0,
    height: bbox.y1 - bbox.y0,
  };
}
```

These coordinates relate to the image used for recognition. If the UI displays the image at a different CSS size, scale the box coordinates proportionally. For example, if the displayed width is half the source width, multiply x coordinates and widths by `0.5`. Account for cropping and device pixel ratios as well.

## Draw an overlay carefully

Use a positioned wrapper around the image and add absolutely positioned boxes. The wrapper should match the displayed image dimensions. Render recognized text as text, not HTML. If the image is resized responsively, recalculate overlay scaling whenever its displayed size changes.

```js
const scaleX = displayedWidth / sourceWidth;
const scaleY = displayedHeight / sourceHeight;
const left = bbox.x0 * scaleX;
const top = bbox.y0 * scaleY;
const width = (bbox.x1 - bbox.x0) * scaleX;
const height = (bbox.y1 - bbox.y0) * scaleY;
```

Do not assume scaleX equals scaleY if the image has been stretched. Ideally, preserve the original aspect ratio and use the actual rendered content rectangle.

## Structured output is useful for

- highlighting uncertain words for review;
- selecting a word by clicking on its location;
- showing OCR text beside the relevant region;
- building a reading-order or document-layout view;
- exporting data to another system that needs coordinates.

It does not automatically understand semantic fields. A box around `$18.50` does not prove that value is the total; the application still needs context and validation.

## Exercises

1. What must you request to receive structured block output in current releases?
2. If a word box is 120 pixels wide in the source and the image is shown at 60% width, how wide should its overlay be?
3. Why should loops use `?? []` for potentially missing arrays?
4. Does a bounding box tell you the business meaning of a word?

### Answers

1. Request `blocks: true` in the output argument to `worker.recognize`.
2. `120 * 0.6 = 72` CSS pixels, assuming the display uses the same scale in that dimension.
3. Some output formats or specific images may omit a level or return null; defensive iteration avoids errors on valid partial results.
4. No. It reports location, not semantics. Application logic must determine whether a value is an amount, date, or label.

## Challenge: list low-confidence words

Request `blocks`, traverse available lines and words, and return each word whose confidence is below a configurable threshold, together with its bounding box.

### One solution

```js
function findWordsForReview(blocks, threshold = 70) {
  const flagged = [];
  for (const block of blocks ?? []) {
    for (const paragraph of block.paragraphs ?? []) {
      for (const line of paragraph.lines ?? []) {
        for (const word of line.words ?? []) {
          if (typeof word.confidence === 'number' && word.confidence < threshold) {
            flagged.push({ text: word.text, confidence: word.confidence, bbox: word.bbox });
          }
        }
      }
    }
  }
  return flagged;
}
```

The threshold is an example. Measure it on your own known transcriptions, and verify the field names against the installed API version.

## Key takeaways

- Structured output is optional and must be requested.
- Blocks can contain nested layout elements and bounding boxes.
- Defensive traversal is important because the output structure can vary.
- Scale coordinates from source-image pixels to the displayed image size.

## References

- [Tesseract.js API and output formats](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract.js type definitions](https://github.com/naptha/tesseract.js/blob/master/src/index.d.ts)
