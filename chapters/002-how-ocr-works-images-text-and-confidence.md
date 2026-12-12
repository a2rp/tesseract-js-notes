# Chapter 002: How OCR Works: Images, Text, and Confidence

## Goals

Learn how a picture becomes an OCR result, what confidence can tell you, and how to investigate a result that looks wrong.

## A picture is a grid, not a sentence

A digital image is made from pixels. Each pixel stores a color value, and the full grid creates the picture you see. A printed letter such as `A` is only a pattern of dark and light pixels to the OCR engine. The engine must infer where text regions are, separate lines and words, and classify character shapes.

Imagine a photo of a white page on a dark table. The human eye can ignore the table and focus on the page. OCR also needs to locate the page and its text. If the photo is cropped too tightly, rotated, shadowed, or low resolution, the pixel patterns can become ambiguous.

## A simplified recognition pipeline

The internal Tesseract pipeline is complex and depends on the engine/model configuration. For learning, use this simplified picture:

1. **Input decoding:** read the image file or image-like object.
2. **Page analysis:** estimate text regions, lines, and layout.
3. **Character recognition:** compare image patterns with learned language models.
4. **Text assembly:** combine recognized characters into words and lines.
5. **Result packaging:** return text plus any requested structured outputs.

This explains why OCR can get some parts right and others wrong. A headline might be perfect while a faint footnote is missed. A table may contain correct words but confusing order because reading order is difficult to infer from columns.

## Resolution, scale, and sharpness

Resolution describes how many pixels represent the image. If a 12-point printed word is squeezed into a few pixels, the marks for `e` and `c` may look almost identical. Enlarging the image can help when the original is small, but enlarging cannot restore detail that the camera never captured. A blurry enlarged image is still blurry.

Try comparing a sharp image with a thumbnail. Keep the source and the test transformation separate:

```js
// In a browser, draw an image to a canvas at a chosen size before OCR.
// Upscaling can make small glyphs easier for the OCR engine to inspect,
// but it does not create new detail. Compare it with the original.
const canvas = document.createElement('canvas');
canvas.width = image.naturalWidth * 2;
canvas.height = image.naturalHeight * 2;
const context = canvas.getContext('2d');
context.drawImage(image, 0, 0, canvas.width, canvas.height);
```

This code only creates a larger canvas; pass `canvas` to `worker.recognize(canvas)` in a browser. It is an experiment, not a promise of better accuracy. In many cases, a sharper capture or a crop is more useful than scaling.

## What confidence means

Tesseract.js can return confidence values with recognition output. At a high level, confidence is an engine estimate about its recognition choices. It is useful for identifying output that deserves a closer look, but it is not a calibrated probability that the result is correct. A score of 90 does **not** mean “there is exactly a 90% chance every character is correct.”

Confidence can also differ at different levels. A page may have a broad score; individual words can have their own scores when structured output is requested. A high score on one word does not validate every other word. Always compare the output with the image when accuracy matters.

## Common errors and what they suggest

| OCR symptom | Possible cause | A useful next experiment |
|---|---|---|
| `O` appears where a zero should be | Similar glyphs or wrong context | Crop the region; if it is a numeric-only field, test a character whitelist later |
| Words run together | Low contrast, tight spacing, or segmentation | Use a sharper image and inspect a crop |
| Lines appear in the wrong order | Columns or complex layout | Recognize a smaller region or use structured output |
| Text is empty | Wrong input, blank image, loading issue, or no detectable text | Confirm the image loads and inspect the file dimensions |
| Accents disappear | Incorrect language data or image quality | Select the correct language and test a clearer sample |

Avoid “fixing” errors by blindly changing many options at once. Change one factor, keep the same test image, and compare outputs. This is a small experiment: control the input, change one variable, observe the result.

## A practical evaluation loop

For a project, create a small test set that represents real inputs: good light, dim light, rotation, different fonts, and the languages you expect. For each image, keep the expected text and compare OCR output. You can inspect simple character-level differences manually at first. Later, add measures such as character error rate or word error rate, while remembering that punctuation and whitespace may be less important for some tasks.

Do not judge a change from one convenient sample alone. A threshold or preprocessing step that helps a receipt may harm a document printed in light gray. Use representative examples and record where the system still fails.

## Exercises

1. Explain why a clear photograph can still produce incorrect text.
2. A tiny image reads `S0S` when the page says `SOS`. Name two possible causes and one test for each.
3. True or false: a confidence score of 95 guarantees 95% of the page is correct.
4. Your OCR output contains the right words but columns are mixed together. Which part of recognition is probably difficult?

### Answers

1. OCR must infer characters from pixel shapes; similar glyphs, blur, shadows, language mismatch, or layout can make the inference wrong even if the picture looks understandable to a person.
2. The `O`/`0` shapes may be ambiguous because the source is small or blurry. Try a sharper, higher-resolution capture; also crop the word so the engine sees less surrounding layout. Compare one change at a time.
3. False. Confidence is an engine estimate, not a calibrated guarantee about the page-wide accuracy.
4. Layout analysis and reading-order detection are likely struggling with the columns. Recognize a column or region separately and compare.

## Challenge: create a tiny OCR quality notebook

Pick three non-sensitive images: a sharp page, a small thumbnail, and a tilted page. Run the same language and recognition settings on each. Record the image condition, output, and any suspicious words. Then choose one image and improve only one property—such as cropping or rotation—and record whether the output changes.

### Sample answer format

```text
Image: thumbnail.png
Condition: small, sharp printed label
Expected text: TOTAL 18.50
OCR text: TOTAL 18.5O
Likely confusion: final zero read as letter O
Next test: use the original-resolution image; compare exact output
```

Your results will differ by input and runtime. A good answer is a documented comparison, not a claim that one setting always wins.

## Key takeaways

- OCR infers text from pixel patterns; it does not receive the original words.
- Image quality, resolution, language, and layout each affect the result.
- Confidence helps prioritize review but is not a correctness guarantee.
- Test changes with representative images and vary one factor at a time.

## References

- [Tesseract.js API reference](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract OCR engine](https://github.com/tesseract-ocr/tesseract)
