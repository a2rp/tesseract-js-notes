# Chapter 032: Testing, Mocking, and Quality Checks

## Goals

Separate application behavior tests from slow OCR integration tests, mock the worker at the boundary, and evaluate recognition on a known sample set.

## What should you test?

An OCR feature has several layers:

- input validation (missing, oversized, wrong type);
- application behavior (worker called, text displayed, empty result handled);
- lifecycle cleanup (worker terminates after success/failure);
- integration quality (real image produces acceptable text);
- deployment (worker/core/language assets load in the built app).

Most unit tests should not run OCR on every test case. OCR startup can be slow and results can vary with image, model, and package version. Mock the worker for predictable UI/service logic, then maintain a smaller real-image test set for integration and quality checks.

## Put OCR behind a small function

```js
export async function recognizeText(worker, image) {
  const { data } = await worker.recognize(image);
  return data.text;
}
```

This boundary is easy to unit test. The caller owns the worker, so this helper does not terminate it.

## Example with Vitest

```js
import { describe, expect, it, vi } from 'vitest';
import { recognizeText } from './ocr-service.js';

describe('recognizeText', () => {
  it('returns recognized text from the worker', async () => {
    const worker = {
      recognize: vi.fn().mockResolvedValue({ data: { text: 'Invoice 42' } }),
    };

    await expect(recognizeText(worker, 'sample.png')).resolves.toBe('Invoice 42');
    expect(worker.recognize).toHaveBeenCalledWith('sample.png');
  });

  it('propagates a recognition failure', async () => {
    const worker = {
      recognize: vi.fn().mockRejectedValue(new Error('worker failed')),
    };

    await expect(recognizeText(worker, 'bad.png')).rejects.toThrow('worker failed');
  });
});
```

The test verifies your adapter behavior without downloading language data or processing pixels. Add separate tests for UI states: loading, empty text, success, and failure. If you own worker creation in a service, inject a factory so tests can verify `terminate` is called in `finally`.

## Integration tests with a fixture image

Keep a small, non-sensitive fixture image and its expected transcription. Run a real worker in a dedicated integration test or manual check. Normalize only what the test intends to ignore—for example, line-ending differences. Do not normalize away character errors. OCR output may shift across library/model versions, so review fixture changes rather than blindly updating snapshots.

For a collection, evaluate character/word errors and important field accuracy. A single “hello world” image is not enough to validate receipts, tables, handwriting, or multilingual pages.

## Test worker cleanup

If your code creates a worker, cleanup is part of behavior. Mock both the factory and `terminate`:

```js
const worker = {
  recognize: vi.fn().mockResolvedValue({ data: { text: 'OK' } }),
  terminate: vi.fn().mockResolvedValue(undefined),
};
const createWorkerMock = vi.fn().mockResolvedValue(worker);
```

Call the service and assert `terminate` was awaited on both success and recognition failure. Ensure a worker that was never created is not dereferenced in cleanup.

## Build and deployment checks

Run type-checks and build checks, then serve the production output and perform at least one real OCR job. This catches worker URLs, WebAssembly assets, language-data hosting, base-path, and CORS problems that mocks cannot find.

## Exercises

1. Why mock `worker.recognize` in most unit tests?
2. Name two behaviors a real-image integration test can validate that a mock cannot.
3. Why should OCR snapshot changes be reviewed after an upgrade?
4. What should a test check about a worker created by the service?

### Answers

1. Mocks make tests fast and deterministic without repeatedly loading engine assets or running expensive OCR.
2. Actual recognition quality and runtime loading of worker/core/language assets are examples.
3. Recognition output may change because the library/model changed; blindly accepting a new snapshot could conceal accuracy regressions.
4. It should be terminated after success and after recognition failure, while avoiding a cleanup call if creation never returned a worker.

## Challenge: test a success and failure path

Write two unit tests for `recognizeText`: one returns a result string, one rejects with an error. Add one integration test that loads a known fixture and compares normalized output.

### Example integration assertion

```js
const { data } = await worker.recognize(fixtureImage);
const actual = data.text.replace(/\r\n/g, '\n').trim();
expect(actual).toBe('Invoice 42');
```

Run the fixture test intentionally and review any output change when updating Tesseract.js, trained data, or preprocessing. Keep the worker termination in the integration test's `finally` block.

## Key takeaways

- Test UI/service logic with a mocked worker; reserve real OCR for integration/quality checks.
- Cover empty, success, failure, and cleanup paths.
- Use representative fixture images and review output changes after upgrades.
- Test the production build with real assets; mocks cannot validate deployment URLs.

## References

- [Vitest documentation](https://vitest.dev/guide/)
- [Tesseract.js API](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract.js examples](https://github.com/naptha/tesseract.js/blob/master/docs/examples.md)
