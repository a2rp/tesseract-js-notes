# Chapter 019: Rotation, Skew, and Page Layout

## Goals

Distinguish page rotation from skew, test orientation detection, and understand when a manual image transform is more reliable.

## Rotation and skew are different

- **Rotation** turns a page by a noticeable angle, often 90, 180, or 270 degrees because a phone was held sideways or the image metadata was ignored.
- **Skew** is a small tilt: text baselines slope a few degrees because the paper was not aligned with the camera.
- **Perspective distortion** happens when the camera points at the page from an angle, making a rectangle look like a trapezoid.

These problems need different fixes. Correcting a 90-degree rotation does not necessarily deskew slanted lines. A perspective correction may require a computer-vision step beyond a simple canvas rotation.

## Orientation and script detection

Tesseract has an Orientation and Script Detection (OSD) operation exposed through `worker.detect`. In current Tesseract.js versions, OSD needs the legacy engine core and language data enabled; those are not included by default. Check the installed version and asset setup before using it.

```js
const worker = await createWorker('eng', 1, {
  legacyCore: true,
  legacyLang: true,
});

try {
  const { data } = await worker.detect(image);
  console.log(data.orientation_degrees, data.orientation_confidence);
  console.log(data.script, data.script_confidence);
} finally {
  await worker.terminate();
}
```

OSD estimates orientation and script; it is not the same as recognizing the page text. It may not work well on a tiny crop or a page with very little text. Do not use it as the only quality check. For a known form that users always photograph sideways, a simple explicit rotate control can be more predictable.

## Rotate a browser image on canvas

For a simple quarter-turn, draw the source image onto a canvas with swapped width/height:

```js
function rotateClockwise90(image) {
  const canvas = document.createElement('canvas');
  canvas.width = image.naturalHeight;
  canvas.height = image.naturalWidth;
  const context = canvas.getContext('2d');
  if (!context) throw new Error('Canvas is not available.');

  context.translate(canvas.width, 0);
  context.rotate(Math.PI / 2);
  context.drawImage(image, 0, 0);
  return canvas;
}

const rotated = rotateClockwise90(imageElement);
const { data } = await worker.recognize(rotated);
```

Rotation direction matters. Test with a clearly labeled sample, show the transformed image to the user, and let the user rotate left/right when automatic orientation is uncertain. For arbitrary angles, calculate a canvas large enough to contain the rotated image or the corners may be clipped.

## Straighten skew and improve layout

For a small deskew, estimate the angle from the page/text lines and rotate by the opposite angle. Estimating the angle reliably is a separate computer-vision problem; a basic canvas rotation does not discover it automatically. Consider a dedicated image-processing library if the product needs robust perspective correction or automatic deskew.

After correcting the image, compare OCR results with the unmodified input. Tesseract may already handle some layout variations, and aggressive correction can introduce interpolation blur. Preserve the original and apply transformations only when they help your sample set.

## Page layout still matters

Even a correctly rotated page may contain columns, captions, vertical text, or boxes. OCR must infer reading order. When a document layout is known, crop regions or choose a suitable segmentation mode. If reading order is wrong, inspect structured output and consider processing columns separately rather than assuming rotation is the cause.

## Exercises

1. What is the difference between rotation and skew?
2. What does `worker.detect` return conceptually?
3. Why might OSD be a poor fit for a tiny image containing one word?
4. If lines are read in the wrong order on an upright two-column page, is rotation necessarily the cause?

### Answers

1. Rotation turns the image by a larger angle; skew is a smaller tilt that makes text lines slope.
2. Orientation/script-detection data, not the normal recognized page text.
3. OSD has little text evidence to analyze and requires legacy core/language assets, which add setup and are not enabled by default in current versions.
4. No. Reading-order/layout analysis is more likely; try processing columns or regions separately.

## Challenge: add a manual rotation option

Add a clockwise-90-degree transformation and an OCR call. Display which orientation the user selected, and explain how you would test that no corners were clipped.

### One solution

Use `rotateClockwise90` above, pass the returned canvas to `worker.recognize`, and show that canvas as the preview. Test with a wide image containing text close to all four edges. Confirm the output canvas dimensions are swapped and that all four corners remain visible before judging OCR quality.

## Key takeaways

- Rotation, skew, perspective, and reading order are separate problems.
- `worker.detect` performs OSD and requires legacy assets in current versions.
- Canvas can apply a known rotation but does not estimate an arbitrary skew.
- Always compare transformed and original images, preserving the source.

## References

- [Tesseract.js API: `worker.detect`](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract.js v5 changes: OSD and legacy assets](https://github.com/naptha/tesseract.js/releases)
- [MDN: Canvas transforms](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/rotate)
