# Chapter 007: Understanding Workers and Their Lifecycle

## Goals

Learn what a Tesseract.js worker manages, when to reuse it, and how to guarantee that it is cleaned up.

## What is a worker?

A worker is an object that manages a Tesseract OCR instance in a browser Web Worker or a Node.js worker thread. The worker setup loads the engine and the selected language data. Since this takes time, `createWorker` returns a promise. Once ready, the object exposes methods such as `recognize`, `setParameters`, and `terminate`.

Treat the worker like a small, expensive tool you switch on before a job. You do not need to create a new one for every page. The official project recommends creating a worker once, recognizing multiple images, then terminating once after the batch.

## A worker's lifecycle

```text
not created -> createWorker(language) -> ready -> recognize one or more inputs
                                      -> terminate() -> finished
```

`terminate()` releases worker resources. After termination, do not call `recognize` on that same worker. If more OCR is needed later, create another worker. A terminated worker is not a paused worker.

## Reuse for a sequential batch

```js
import { createWorker } from 'tesseract.js';

async function readImages(images) {
  const worker = await createWorker('eng');
  const results = [];

  try {
    for (const image of images) {
      const { data } = await worker.recognize(image);
      results.push({ image, text: data.text });
    }
    return results;
  } finally {
    await worker.terminate();
  }
}

const results = await readImages(['page-1.png', 'page-2.png']);
for (const result of results) {
  console.log(result.image, result.text);
}
```

This is sequential: page 2 starts after page 1 finishes. The code pays startup cost once, stores each result, and terminates even if one recognition fails. If a single image fails, this simple version stops the batch and rethrows the error after cleanup. Later batch chapters show per-item failures and scheduling.

## Reuse in an interactive page

For repeated user actions, create a worker when the user enters the OCR tool, keep it while the tool is active, and terminate it when the user leaves or when the app shuts down. Do not create a worker at the top level of every component render. In frameworks, setup belongs in a controlled effect or service, with cleanup that matches the component lifetime.

There is a tradeoff: keeping a worker ready can make the next recognition start faster, but it uses memory while idle. For a one-shot screen, create and terminate around the operation. For a session with many images, reuse it and provide an explicit cleanup boundary.

## Ownership: who terminates it?

Give each worker one clear owner. If a helper creates a worker, that helper should usually terminate it. If a caller passes a worker into a helper, the caller owns cleanup. Ambiguous ownership leads to either leaked workers or helpers terminating resources other parts of the application still need.

One pattern for a reusable service:

```js
export async function createOcrService(language = 'eng') {
  const worker = await createWorker(language);
  return {
    recognize: (image) => worker.recognize(image),
    close: () => worker.terminate(),
  };
}
```

The caller must call `close()` when done. Production code can make `close()` idempotent or track a closed state if multiple cleanup paths are possible. Do not pretend this service can still recognize after `close`.

## Failure cases

- `createWorker` can reject if the worker or required assets cannot be loaded. If it rejects before returning a worker, there is no worker reference to terminate.
- `recognize` can reject after a worker was created. Put termination in `finally`.
- A browser tab can close unexpectedly. The browser will reclaim its resources, but your code should still clean up during normal navigation/unmount paths.
- Repeatedly creating workers may increase startup time and memory pressure. Reuse is usually the first improvement before adding concurrency.

## Exercises

1. Why is creating one worker per image often inefficient?
2. Can a terminated worker be used for another `recognize` call?
3. In `readImages`, what happens to the worker if the second image throws an error?
4. If `recognizeImage(worker, image)` receives a worker as an argument, who should normally terminate it?

### Answers

1. Each new worker repeats initialization and asset-loading work and may add memory pressure. Reusing one worker avoids repeated startup for a sequence.
2. No. Termination ends that worker; create a new worker if you need to do more work.
3. The loop stops, `finally` runs, and the worker is terminated. The error then propagates to the caller because this example does not catch it inside the loop.
4. Usually the owner/caller that created the worker. The helper should document ownership and should not terminate a borrowed resource unexpectedly.

## Challenge: process several images and always clean up

Write `readImages(images)` using one English worker, process the images in order, and return an array of strings. Ensure cleanup happens even when recognition rejects.

### One solution

```js
async function readImages(images) {
  const worker = await createWorker('eng');
  try {
    const texts = [];
    for (const image of images) {
      const { data } = await worker.recognize(image);
      texts.push(data.text);
    }
    return texts;
  } finally {
    await worker.terminate();
  }
}
```

The loop is intentionally sequential. Do not replace it with `Promise.all` on one worker unless the API and intended concurrency behavior are understood; a single worker is one OCR engine instance, not an unlimited parallel pool.

## Key takeaways

- A worker manages OCR engine state and language data.
- Reuse a worker for several images, then terminate it once.
- Terminated workers cannot be reused.
- Define a clear owner and use `finally` to prevent resource leaks.

## References

- [Tesseract.js API: createWorker and terminate](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Workers vs. schedulers](https://github.com/naptha/tesseract.js/blob/master/docs/workers_vs_schedulers.md)
