# Chapter 018: Image Preprocessing for Better OCR

## Goals

Improve difficult inputs with measured preprocessing, understand common transformations, and avoid damaging a good image with unnecessary edits.

## Begin with the original

Preprocessing changes the pixels given to OCR. It can help when it removes irrelevant background or improves contrast, but it can also erase thin characters. Keep the original image and compare any processed version against it. Change one property at a time, use a representative set, and record the result.

Common useful operations include:

- **Crop:** remove large blank borders or unrelated content.
- **Resize:** make very small printed text easier to inspect, while preserving aspect ratio.
- **Grayscale:** remove color variation when color itself is not useful.
- **Contrast adjustment:** make dark text stand out from a light background.
- **Binarization:** convert pixels into dark/light values with a threshold; helpful for some scans but harmful for anti-aliased or faint text.
- **Deskew/rotate:** straighten lines before recognition.

Do not apply every operation to every image. A sharp clean screenshot may need no preprocessing at all.

## A simple grayscale and threshold experiment

The following browser helper draws a loaded image to a canvas, converts it to grayscale, and applies a hard threshold. It is intentionally a learning experiment, not a universal best setting:

```js
function makeBinaryCanvas(image, threshold = 170) {
  const canvas = document.createElement('canvas');
  canvas.width = image.naturalWidth;
  canvas.height = image.naturalHeight;
  const context = canvas.getContext('2d', { willReadFrequently: true });
  if (!context) throw new Error('Canvas is not available.');

  context.drawImage(image, 0, 0);
  const pixels = context.getImageData(0, 0, canvas.width, canvas.height);

  for (let index = 0; index < pixels.data.length; index += 4) {
    const gray = Math.round(
      0.2126 * pixels.data[index] +
      0.7152 * pixels.data[index + 1] +
      0.0722 * pixels.data[index + 2]
    );
    const value = gray < threshold ? 0 : 255;
    pixels.data[index] = value;
    pixels.data[index + 1] = value;
    pixels.data[index + 2] = value;
  }

  context.putImageData(pixels, 0, 0);
  return canvas;
}

const processed = makeBinaryCanvas(imageElement, 170);
const { data } = await worker.recognize(processed);
```

The grayscale formula approximates human brightness sensitivity. The threshold of `170` is just an initial test value; try several values and inspect the result visually. `getImageData` may fail for a canvas tainted by a cross-origin image, so use a same-origin image or proper CORS headers. Large canvases can be expensive in memory.

## Crop and resize

Cropping is often the simplest improvement. A page photo with a table and shadow may contain only one small field you need. Crop the field with enough margin to avoid cutting off marks. When resizing, preserve the aspect ratio; stretching characters changes their shape. Upscaling can make small text more legible to the engine, but it cannot recover missing focus or detail.

## Thresholding can make things worse

A global threshold assumes one brightness cutoff works across the whole image. Uneven lighting can cause a threshold to remove faint text in a shadowed region or turn paper texture into noise. If binarization hurts one part of the page, return to the original and test another strategy rather than endlessly adjusting a number.

## Build a before/after test

For each sample image, record expected text, original OCR output, transformed OCR output, and the specific transformation. Compare spelling, punctuation, line order, and important fields. A visually cleaner image is not automatically an OCR improvement, and a slightly noisy image may still contain correct OCR output.

## Exercises

1. Why should you preserve the original image before preprocessing?
2. Does enlarging a blurred image recreate the fine details that the camera failed to capture?
3. When might cropping improve recognition?
4. Why can a hard black/white threshold erase useful text?

### Answers

1. You need a baseline and a way to retry or audit the result. Preprocessing can remove information, so the original should remain available.
2. No. It increases pixel dimensions but cannot restore details that were never captured.
3. When irrelevant background or layout distracts from a known text region, provided the crop keeps all characters and context.
4. Faint strokes can fall on the wrong side of the threshold and disappear; uneven lighting can also make one global cutoff unsuitable for the entire page.

## Challenge: compare three preprocessing variants

Use one sample image and create three candidates: original, cropped, and grayscale/thresholded. Run the same worker language and settings on each. Record expected text, actual text, and which version is easiest to review. Do not change the PSM at the same time.

### Sample answer

```text
Original: “Order No. 1085” -> OCR “Order No. 1085”
Crop:     “Order No. 1085” -> OCR “Order No. 1085”
Threshold: “Order No. 1085” -> OCR “Order N0. 1O85”
Conclusion: the crop reduced surrounding clutter; thresholding damaged O/0 distinction.
```

Your conclusion should follow your own sample results; another image may behave differently.

## Key takeaways

- Keep the original and compare every transformed version.
- Crop and scale carefully; preserve the aspect ratio and character strokes.
- Grayscale and thresholding are experiments, not guaranteed improvements.
- Evaluate output against known text, not only how the image looks.

## References

- [Tesseract.js API: supported image inputs and processed images](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [MDN: Canvas pixel manipulation](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial/Pixel_manipulation_with_canvas)
