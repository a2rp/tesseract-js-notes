# Chapter 029: Caching and Avoiding Duplicate Work

## Goals

Distinguish Tesseract.js asset caching from caching OCR results, prevent duplicate jobs in an interface, and make cache decisions that respect privacy.

## Two kinds of caching

There are two different ideas that are easy to confuse:

1. **Engine/language asset cache:** Tesseract.js can cache worker-related or trained-data assets so they do not need to be downloaded again. Options such as `cachePath` and `cacheMethod` affect this behavior. In browsers, language data may be cached using browser storage; Node.js may use a filesystem cache depending on configuration.
2. **Application result cache:** your app stores recognized text so the same unchanged image/settings do not need OCR again. This is your application's responsibility; do not assume Tesseract.js automatically caches OCR results.

Asset cache example:

```js
const worker = await createWorker('eng', undefined, {
  cacheMethod: 'write',
});
```

The API describes cache methods such as `write`, `readOnly`, `refresh`, and `none`. Check the exact semantics for your installed version. Use the default unless you have a deployment requirement, and ensure local cache permissions and limits are appropriate.

## Avoid duplicate clicks and jobs

Disable the action while a recognition is active. If a user changes the selected file, track which request produced each result so an older job does not overwrite newer state. For batch submissions, use a queue and an idempotent job identifier where appropriate.

```js
let activeJob = false;

async function runOnce(worker, image) {
  if (activeJob) return null;
  activeJob = true;
  try {
    return await worker.recognize(image);
  } finally {
    activeJob = false;
  }
}
```

In a UI, pair this guard with a visible disabled/busy button. In React or another framework, use state for display and a ref or service-level lock if multiple events can arrive before state updates.

## Application-level OCR result cache

If repeat recognition is common and privacy policy permits it, cache by a stable key that includes all settings affecting output:

```text
image identity + image version + Tesseract.js/model version
+ language set + recognition options + output formats
```

If any of these change, the result may change. A robust key can use a content hash, but hashing a very large image also costs time; an application may instead use a stable upload ID and modification version. Never use only the filename: different files can share a name.

Store only the data you need. OCR text can be more sensitive and easier to search than the original image. Apply expiration, deletion, access control, and encryption policies as appropriate. Browser storage is not a secure vault and can be cleared by the user or browser.

## Stale and invalid cache entries

Asset caches can become stale after a package/model upgrade or custom deployment. Use versioned asset paths or a cache key that changes with the version. If results change after a library upgrade, clear or invalidate application result caches only after checking that the source/settings remain identical. Do not make every request use `refresh`; that can defeat caching and create unnecessary downloads.

## Exercises

1. Does Tesseract.js's trained-data cache automatically save recognized text results?
2. Why is the filename alone a weak key for cached OCR output?
3. Name three settings that can affect an OCR result and should be considered in a cache key.
4. Why should OCR result storage have a retention policy?

### Answers

1. No. Asset caching and application-level result caching are separate concerns.
2. Two different images can have the same filename, and a file may be replaced while retaining its name.
3. Language set, package/model version, page segmentation/recognition options, image version, and requested output formats are examples.
4. Extracted text can contain personal, financial, or confidential data and may be more searchable than the original image.

## Challenge: design a cache key and duplicate guard

Write a function that creates a cache key from a stable image ID, image revision, package/model version, language array, and a settings object. Also prevent a second OCR request from starting while the same UI action is busy.

### One solution

```js
function makeOcrKey({ imageId, revision, version, languages, settings }) {
  const languageKey = [...languages].sort().join(',');
  const settingsKey = Object.entries(settings)
    .sort(([left], [right]) => left.localeCompare(right))
    .map(([key, value]) => `${key}:${JSON.stringify(value)}`)
    .join(',');
  return [imageId, revision, version, languageKey, settingsKey].join('|');
}

const inFlight = new Set();
async function recognizeWithGuard(key, work) {
  if (inFlight.has(key)) return { skipped: true };
  inFlight.add(key);
  try {
    return { skipped: false, result: await work() };
  } finally {
    inFlight.delete(key);
  }
}
```

The example assumes flat settings. For nested objects, use a stable serializer that sorts keys recursively. Add cache expiration and access controls before storing any recognized text.

## Key takeaways

- Asset caching and OCR result caching are different systems.
- Include image revision, model/language, and settings in an application result key.
- Prevent duplicate work with in-flight guards and queues.
- Treat cached OCR output as sensitive data and set retention limits.

## References

- [Tesseract.js API: cache options](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract.js local installation](https://github.com/naptha/tesseract.js/blob/master/docs/local-installation.md)
