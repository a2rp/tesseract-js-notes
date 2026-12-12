# Chapter 012: Progress, Logging, and Status Events

## Goals

Report useful OCR status to users, convert progress values into a progress bar, and avoid treating worker logs as exact time estimates.

## The logger callback

Tesseract.js accepts a `logger` function in worker options. It receives messages with properties such as `status`, `progress`, and job/worker identifiers. The status can describe setup stages or recognition work. Progress is numeric and is normally represented from 0 to 1 for the current reported stage.

```js
const worker = await createWorker('eng', undefined, {
  logger: (message) => {
    console.log(message.status, message.progress);
  },
});
```

In a browser interface, translate this into readable text:

```js
function describeProgress({ status, progress }) {
  const percent = Math.round(progress * 100);
  return `${status}: ${percent}%`;
}
```

The callback may fire several times for different stages. Do not assume the progress number is a complete end-to-end time estimate. A stage can finish and another can begin; the number may move in a way that looks like it restarted. Keep the status label visible with the percent so users know what the number means.

## A browser progress indicator

```html
<label for="ocr-progress">OCR progress</label>
<progress id="ocr-progress" max="100" value="0">0%</progress>
<p id="ocr-status" role="status" aria-live="polite">Waiting for an image.</p>
```

```js
const progressBar = document.querySelector('#ocr-progress');
const statusText = document.querySelector('#ocr-status');

const worker = await createWorker('eng', undefined, {
  logger: ({ status, progress }) => {
    const percent = Math.max(0, Math.min(100, Math.round(progress * 100)));
    progressBar.value = percent;
    statusText.textContent = `${status} — ${percent}%`;
  },
});
```

The `progress` element gives browsers a native progress bar. A real page should show a final “complete” or “could not finish” message after recognition, since the worker's last callback is not a substitute for handling the returned promise. If exact percentages are confusing, show an indeterminate spinner plus the current stage.

## Do not overwhelm assistive technology

An `aria-live` region can announce changes to screen readers. If you update it many times per second, announcements become noisy and make the page harder to use. Keep updates meaningful: throttle repeated messages or update visible percentages frequently while announcing only stage changes in a separate polite status region. Always provide a text alternative to a visual-only spinner or bar.

For long work, tell users that they can wait or cancel if cancellation is supported by your application design. Avoid promising “30 seconds left” unless you have measured a reliable estimate for similar inputs.

## Logging for debugging

During development, logging the full message is useful:

```js
logger: (message) => console.debug('[ocr]', message)
```

In production, avoid logging sensitive OCR text or image contents. Status and timing may still reveal workflow details, so log only what your operational policy allows. For a support report, prefer a request/job ID and non-sensitive status code over a document's recognized contents.

## Progress with multiple images

When processing a batch, the callback progress can be per current job, not total batch progress. To show batch progress, count completed images separately:

```js
for (let index = 0; index < files.length; index += 1) {
  statusText.textContent = `Reading image ${index + 1} of ${files.length}`;
  await worker.recognize(files[index]);
}
```

You can combine the current image number with per-job stage progress, but be explicit: “Image 2 of 5 — recognizing, 40%” is clearer than a misleading single percentage that jumps between jobs.

## Exercises

1. What kind of values does the logger provide?
2. Why should the interface show the stage label with the percentage?
3. Why can announcing every logger callback through `aria-live` be harmful?
4. Is the logger callback alone proof that `recognize` succeeded?

### Answers

1. Progress/status messages with fields such as a stage name, numeric progress, and job/worker identifiers.
2. Progress may apply to a stage and can restart for another phase. The label explains what the percentage describes.
3. Rapid repeated announcements can overwhelm screen-reader users. Throttle or announce meaningful state changes instead.
4. No. Await the `recognize` promise and handle its resolved result or rejection. The logger is supplemental feedback.

## Challenge: make progress understandable

Add progress feedback to an OCR page. Show “Preparing OCR” before worker creation, include the current stage and percentage in visible text, show a completion message after `recognize`, and show a retry-friendly message if it fails.

### One solution

```js
let worker;
status.textContent = 'Preparing OCR…';
try {
  worker = await createWorker('eng', undefined, {
    logger: ({ status: stage, progress }) => {
      const percent = Math.round(progress * 100);
      status.textContent = `${stage} — ${percent}%`;
    },
  });
  const { data } = await worker.recognize(file);
  output.textContent = data.text || '(No readable text detected.)';
  status.textContent = 'Finished. Review the extracted text.';
} catch (error) {
  console.error(error);
  status.textContent = 'OCR could not finish. Check the image and try again.';
} finally {
  if (worker) await worker.terminate();
}
```

For a production screen, update accessible announcements at a calmer rate than visual progress if the callback is frequent.

## Key takeaways

- Use the worker logger to report stage and progress information.
- Treat progress as feedback, not a precise time prediction.
- The awaited recognition promise determines success or failure.
- Keep visible status accessible without flooding live announcements or logs.

## References

- [Tesseract.js API: worker options and logger](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [MDN: `<progress>` element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/progress)
- [WAI-ARIA live regions](https://www.w3.org/WAI/ARIA/apg/patterns/alert/)
