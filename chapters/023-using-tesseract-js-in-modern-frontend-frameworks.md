# Chapter 023: Using Tesseract.js in Modern Frontend Frameworks

## Goals

Use Tesseract.js from a component-based app without creating workers during render, and understand how cleanup and asynchronous state updates interact.

## The core rule: do not create a worker during render

Framework render functions should stay predictable. Creating an OCR worker inside a React component body can start a new worker on every render, wasting downloads and memory. Create it in a controlled lifecycle hook or a separate service and clearly define who owns and terminates it.

## A React lifecycle example

This simplified component creates one worker when mounted, uses it after a user chooses an image, and terminates it when the component unmounts:

```jsx
import { useEffect, useRef, useState } from 'react';
import { createWorker } from 'tesseract.js';

export function OcrPanel() {
  const workerRef = useRef(null);
  const [ready, setReady] = useState(false);
  const [file, setFile] = useState(null);
  const [text, setText] = useState('');
  const [status, setStatus] = useState('Preparing OCR…');

  useEffect(() => {
    let cancelled = false;
    let ownedWorker;

    async function setup() {
      try {
        ownedWorker = await createWorker('eng');
        if (cancelled) {
          await ownedWorker.terminate();
          return;
        }
        workerRef.current = ownedWorker;
        setReady(true);
        setStatus('Choose an image.');
      } catch (error) {
        if (!cancelled) setStatus('OCR could not start. Check your connection and retry.');
        console.error(error);
      }
    }

    setup();
    return () => {
      cancelled = true;
      workerRef.current = null;
      if (ownedWorker) void ownedWorker.terminate();
    };
  }, []);

  async function recognize() {
    const worker = workerRef.current;
    if (!ready || !worker || !file) return;
    setStatus('Recognizing…');
    try {
      const { data } = await worker.recognize(file);
      setText(data.text);
      setStatus('Finished. Review the text.');
    } catch (error) {
      console.error(error);
      setStatus('Could not read that image. Try another one.');
    }
  }

  return (
    <section>
      <label>Choose image <input type="file" accept="image/*"
        onChange={(event) => setFile(event.target.files?.[0] ?? null)} /></label>
      <button disabled={!ready || !file} onClick={recognize}>Recognize</button>
      <p role="status" aria-live="polite">{status}</p>
      <pre>{text}</pre>
    </section>
  );
}
```

This shows the important lifetime ideas, but a production component needs loading/progress states, file validation, disabling during recognition, and careful handling if the component unmounts while `recognize` is running. State updates after unmount should be avoided; a cancellation flag can be checked before setting state. Framework development modes may mount, clean up, and mount effects more than once to detect unsafe effects, so setup/cleanup must be correct rather than relying on “exactly once.”

## Avoid stale closures and duplicate jobs

The `recognize` handler reads the latest `file` from React state when invoked. For a real product, disable the button while a job runs and consider tracking a request identifier so an older result cannot overwrite a newer selection. If the user selects a new image during recognition, decide whether to wait, ignore the stale result, or queue the next job.

## Separate the OCR service from presentation

As the application grows, move worker setup/recognition into a small service or hook. Components should coordinate UI state; a service can own worker configuration and cleanup. Keep the boundary simple: pass a `File` in and return text plus any requested structured data. Do not hide long-running work behind a synchronous-looking function.

## Other frameworks

The same principles apply to Vue, Svelte, Angular, and other frameworks:

- initialize in a lifecycle hook or a reusable service;
- do not initialize during template rendering;
- clean up on unmount/destroy;
- avoid starting duplicate work on reactive state changes;
- keep status and errors in framework state;
- test the production bundler's worker and WASM asset paths.

Framework integration also depends on bundler configuration. If the development server works but production cannot load the worker/core files, inspect emitted asset paths and the official local installation guide.

## Exercises

1. Why is `createWorker()` inside a React component body a bad default?
2. What is the `cancelled` flag doing when setup finishes after unmount?
3. Which lifecycle principle applies to Vue or Svelte too?
4. Why might a stale result overwrite the latest one?

### Answers

1. Rendering can run repeatedly, creating duplicate workers and repeated setup. Worker creation belongs in a controlled lifecycle or service.
2. It detects that the component no longer owns the new worker, terminates it, and avoids writing state after unmount.
3. Create long-lived resources in lifecycle-managed setup and release them in cleanup when the view is destroyed.
4. A previous OCR promise may resolve after a newer selection/job, so the handler could write old text unless the app tracks request identity or ignores stale completions.

## Challenge: prevent duplicate recognition

Add an `isBusy` state. Disable the button while `recognize` runs, set it back to false in `finally`, and ensure an error still allows the user to retry.

### One solution

```jsx
const [isBusy, setIsBusy] = useState(false);

async function recognize() {
  if (isBusy || !workerRef.current || !file) return;
  setIsBusy(true);
  try {
    const { data } = await workerRef.current.recognize(file);
    setText(data.text);
  } catch (error) {
    console.error(error);
    setStatus('Recognition failed. You can try again.');
  } finally {
    setIsBusy(false);
  }
}
```

In React, state updates are asynchronous; for strict duplicate prevention under rapid events, use a ref-based lock in addition to UI disabling. Always consider unmount cleanup before updating component state.

## Key takeaways

- Do not create workers during render; tie them to a component/service lifecycle.
- Clean up workers on unmount, including workers whose setup resolves late.
- Prevent duplicate/stale jobs and make busy/error states visible.
- Verify worker and WASM asset paths in the production build, not only development.

## References

- [Tesseract.js API](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [React: `useEffect`](https://react.dev/reference/react/useEffect)
- [Tesseract.js local installation](https://github.com/naptha/tesseract.js/blob/master/docs/local-installation.md)
