# Chapter 014: Recognition Options and Page Segmentation

## Goals

Choose a suitable page segmentation assumption, crop a region, and adjust OCR behavior without changing many settings at once.

## What segmentation means

Before it reads words, OCR must estimate how text is arranged. Is the image a full page, one column, one paragraph, a line, or a single word? Page segmentation mode (PSM) tells Tesseract which layout assumption to try. A wrong assumption can produce merged lines or missed regions even when the letters themselves are sharp.

For example:

- A photograph of a normal page needs an automatic layout assumption.
- A cropped address line is more like one line of text.
- A crop containing only a label may be one word.
- A page with text scattered in multiple places may be sparse text.

Names and numeric values are defined by the underlying Tesseract API and exposed in Tesseract.js. Common modes include automatic page segmentation, single block, single line, single word, and sparse text. Check the `PSM` enum in the installed package's API/types rather than memorizing numbers from an old tutorial.

## Set a segmentation mode

`worker.setParameters` configures the underlying Tesseract engine. For a cropped single line, a common Tesseract value is `7` (`SINGLE_LINE`):

```js
await worker.setParameters({
  tessedit_pageseg_mode: '7',
});

const { data } = await worker.recognize(image);
console.log(data.text);
```

The parameter may be supplied as a string because Tesseract variables are passed through the JavaScript wrapper. If your installed type definitions expose the `PSM` enum, prefer the named enum member (for example, `PSM.SINGLE_LINE`) to avoid unexplained magic values. Always verify the enum name/value for your version.

Parameters set on a worker affect subsequent recognition jobs until changed. If the same worker handles a full page and then a line crop, either set the appropriate mode before each job or use a carefully tested per-recognition options object if supported by your version. Do not accidentally leave a restrictive single-line mode active for later full-page inputs.

## Cropping and segmentation work together

```js
const region = { left: 40, top: 120, width: 640, height: 90 };
await worker.setParameters({ tessedit_pageseg_mode: '7' });
const { data } = await worker.recognize(image, { rectangle: region });
console.log(data.text);
```

The rectangle tells the engine where to look; the segmentation mode tells it what shape of text layout to expect in that region. Coordinates refer to pixels in the original image. A crop should include the complete characters and enough context to preserve spacing. If you crop too tightly or choose the wrong mode, the result may become worse.

## Tune with controlled experiments

Start with the default on your sample image. Then change one factor:

1. Keep the original image and language fixed.
2. Change only the crop or only the segmentation mode.
3. Compare the output against expected text.
4. Record which documents improved and which regressed.

Do not make one PSM setting the global default merely because it fixes one test image. A mode that fits a single receipt field can be poor for a page with paragraphs. For a product that accepts different layouts, allow different modes per document type or let the user crop a region.

## Whitelists and field-specific constraints

For a field known to contain digits only, Tesseract supports parameters such as `tessedit_char_whitelist`. This can help narrow recognition choices, but it is not validation and can cause letters or punctuation to disappear when the assumption is wrong. Use constraints only for a field with a well-defined character set, and validate the returned value in your own code. For example, a date parser should still check that the recognized date is a real calendar date.

## Exercises

1. Which mode is a more reasonable experiment for a crop containing one printed line: full-page automatic layout or single-line layout?
2. What do `rectangle` and PSM control, respectively?
3. Why can setting a single-line mode globally harm later full-page recognition?
4. Does a digits-only whitelist guarantee a correct account number?

### Answers

1. Single-line layout is a reasonable experiment because it matches the crop's expected structure. Compare it with the default on representative images.
2. `rectangle` limits the pixels analyzed; PSM describes the expected text/page layout within the analyzed input.
3. Worker parameters persist for later jobs. A full page no longer matches the restrictive single-line assumption, so set the mode deliberately for each job type.
4. No. It only constrains candidate characters. It does not ensure the digits are correct; validate format and require review for high-impact data.

## Challenge: reusable line-reader function

Create a helper that sets a line mode, recognizes a crop, trims the output, and returns it. Then explain how you prevent that setting from affecting a later page-recognition job.

### One solution

```js
async function readLine(worker, image, rectangle) {
  await worker.setParameters({ tessedit_pageseg_mode: '7' });
  const { data } = await worker.recognize(image, { rectangle });
  return data.text.trim();
}

async function readPage(worker, image) {
  // Restore a tested full-page mode before the next job.
  await worker.setParameters({ tessedit_pageseg_mode: '3' });
  const { data } = await worker.recognize(image);
  return data.text;
}
```

The numeric values correspond to common Tesseract PSM values, but use the installed `PSM` enum when available and check the underlying documentation before production use.

## Key takeaways

- PSM describes expected page/text layout; it does not improve image quality by itself.
- Pair a crop with a matching layout assumption when useful.
- Worker parameters persist, so set or restore them deliberately.
- Treat character whitelists as a hint, never as proof of correctness.

## References

- [Tesseract.js API: recognition options and `setParameters`](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract PSM definitions](https://github.com/tesseract-ocr/tesseract/blob/main/include/tesseract/publictypes.h)
