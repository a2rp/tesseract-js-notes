# Chapter 013: Error Handling and Recovery

## Goals

Separate setup, input, and recognition failures; clean up workers reliably; and show users actionable messages without hiding diagnostic details.

## Understand the failure stage

An OCR flow has several steps, and not every error means “the OCR could not read the words”:

1. **Input validation:** no file, unsupported type, or file too large.
2. **Worker creation:** the browser cannot start a worker, or engine/language assets cannot load.
3. **Image decoding:** the input is damaged or cannot be decoded.
4. **Recognition:** the OCR job fails unexpectedly.
5. **Normal empty result:** the job succeeds but no readable text is found.

Use the stage to choose a helpful user message. “Check your connection and retry” is useful for a failed remote asset load; it is not useful for a valid blank image.

## Catch failures and clean up

```js
let worker;
try {
  worker = await createWorker('eng');
  const { data } = await worker.recognize(file);
  if (!data.text.trim()) {
    showMessage('No readable text found. Try a clearer image.');
  } else {
    showText(data.text);
  }
} catch (error) {
  console.error('OCR operation failed:', error);
  showMessage('Could not process this image. Check the file and try again.');
} finally {
  if (worker) await worker.terminate();
}
```

The worker variable starts empty because `createWorker` itself may reject. If it never resolves, there is no worker object to terminate. If recognition fails after creation, `finally` still closes the worker.

## Use `errorHandler` and `catch` for different purposes

The `errorHandler` worker option is a callback for worker-level errors. The promise returned from `createWorker` or `recognize` still needs appropriate `try`/`catch` handling. Do not replace normal promise error handling with only a logger or error callback. Avoid handling the same error twice in a way that hides the original failure.

```js
const worker = await createWorker('eng', undefined, {
  logger: (message) => console.debug('OCR status:', message.status),
  errorHandler: (error) => console.error('Worker error:', error),
});
```

Check the current API for the exact callback behavior of the installed version. Keep raw error details in developer logs, not in a public alert or an OCR result field.

## Fail one image without losing a whole batch

For a batch, decide whether one bad input should stop every job. If it should not, catch errors around each image while keeping outer cleanup around the worker:

```js
const worker = await createWorker('eng');
const results = [];
try {
  for (const file of files) {
    try {
      const { data } = await worker.recognize(file);
      results.push({ fileName: file.name, ok: true, text: data.text });
    } catch (error) {
      results.push({ fileName: file.name, ok: false, error: error.message });
    }
  }
} finally {
  await worker.terminate();
}
```

This design continues after per-image failures. Be careful about what you store in `error`; do not expose stack traces or sensitive local paths to other users. The batch still stops if worker setup fails before the `try` begins. That is often appropriate because no job can proceed without a worker.

## Retry thoughtfully

Retries are useful for temporary network or asset-loading problems, but repeated immediate retries can waste resources or make a service unhealthy. Validate the input first. If a retry is appropriate, limit attempts, explain what is happening, and use a short backoff for transient errors. Do not automatically retry a blank OCR result; first ask for a clearer image or another language.

## Exercises

1. Is an empty `data.text` necessarily an exception?
2. What does the `finally` block protect in the first example?
3. In the batch snippet, why is the per-file `catch` inside the loop?
4. Should every failure automatically trigger unlimited retries?

### Answers

1. No. It is a successfully completed recognition that found no readable text; handle it as a normal outcome.
2. It terminates a worker if one was successfully created, including when `recognize` rejects.
3. It allows the batch to record that one file failed and continue to the next file, while the outer `finally` still cleans up the shared worker.
4. No. Unlimited retries can waste CPU/network and create a loop. Validate first and limit retries to plausible transient failures.

## Challenge: show distinct failure messages

Write a function that distinguishes “no file chosen,” “no text found,” and “OCR operation failed.” Keep detailed exception information in the console while showing a safe message to the user.

### One solution

```js
async function runOcr(file) {
  if (!file) return { kind: 'input-error', message: 'Choose an image first.' };
  let worker;
  try {
    worker = await createWorker('eng');
    const { data } = await worker.recognize(file);
    if (!data.text.trim()) return { kind: 'empty', message: 'No readable text found.' };
    return { kind: 'success', text: data.text };
  } catch (error) {
    console.error(error);
    return { kind: 'failure', message: 'OCR could not finish. Try again.' };
  } finally {
    if (worker) await worker.terminate();
  }
}
```

The caller can render each `kind` as a distinct UI state. In a sensitive system, avoid logging file contents or personally identifying text.

## Key takeaways

- Worker setup failures and recognition failures happen at different stages.
- A blank result is not automatically an error.
- Catch promise failures and terminate successfully created workers in `finally`.
- Batch workflows should explicitly decide whether to stop or continue after one file fails.

## References

- [Tesseract.js API: worker options and errors](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract.js FAQ](https://github.com/naptha/tesseract.js/blob/master/docs/faq.md)
