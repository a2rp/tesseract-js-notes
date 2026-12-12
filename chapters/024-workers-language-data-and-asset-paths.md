# Chapter 024: Workers, Language Data, and Asset Paths

## Goals

Understand the different assets a worker loads, configure local hosting when needed, and diagnose deployment path errors.

## Three different resources

OCR startup may load several separate resources:

1. **Worker script:** coordinates work outside the main UI thread in a browser or worker thread in Node.js.
2. **Core files:** the WebAssembly-backed Tesseract engine builds.
3. **Language data:** trained data for the selected language codes.

An application can successfully import `tesseract.js` while failing later because one of these assets cannot be fetched. Diagnose the specific request in the browser network panel or server logs instead of assuming “the package is broken.”

## Default assets and custom hosting

The library has default asset locations that can change across releases. Use the package's official local installation guide for your pinned version. For offline, restricted-network, or controlled deployments, host the matching worker/core/language assets yourself and point the options to them.

```js
const worker = await createWorker('eng', undefined, {
  workerPath: '/ocr-assets/worker.min.js',
  corePath: '/ocr-assets/core',
  langPath: '/ocr-assets/lang-data',
});
```

This is a configuration pattern, not a ready-to-copy asset package. The files must exist at those URLs and match the installed library/core version. The official API describes `corePath` as a directory that contains the supported core builds. Avoid pointing it to one hardcoded `.js` build: the library needs to select a suitable build for the environment.

`langPath` is a directory path for trained data and the API guidance says not to include a trailing slash. If the data is gzipped, the `gzip` option must match how it is hosted. Check status codes, content type, CORS, and actual file names in the network tools.

## Vite and static hosting

One option is to put assets in a static public directory that the bundler copies without transforming them. Then configure the deployed public base path correctly. A site hosted at `https://example.com/app/` may need paths under `/app/ocr-assets/`, not `/ocr-assets/`. Relative and absolute path behavior differs between build systems; test the exact production URL.

Do not copy assets from an arbitrary CDN version that differs from the JavaScript package. Keep the wrapper, core files, and language data compatible and update them together after testing.

## Caching

Tesseract.js options include cache configuration such as `cachePath` and `cacheMethod`. Browser caching may use IndexedDB; Node.js can benefit from a cache directory. Caching can reduce repeated downloads, but it has consequences:

- stale cache after an upgrade can cause confusing incompatibilities;
- a shared server cache needs disk limits and permissions;
- private data should not be placed in a cache intended for public OCR assets;
- `none`, `readOnly`, `refresh`, and default read/write behavior have different tradeoffs.

Use defaults unless you have a concrete reason to change caching, and verify option semantics for your version.

## Troubleshooting a missing asset

1. Confirm the exact URL the worker requested.
2. Open that URL or inspect the HTTP response; check for 404, redirects, or an HTML error page returned with status 200.
3. Verify base path, filename, content type, and CORS policy.
4. Confirm that the assets correspond to the installed Tesseract.js/core version.
5. Clear or change stale cache only after checking the actual mismatch.
6. Test the built application at its real deployment path, not only localhost.

Never solve an asset error by disabling browser security. Fix the hosting path and headers.

## Exercises

1. Name the three broad resource groups a worker may need at startup.
2. Why should `corePath` normally point to the directory of supported builds rather than a single build file?
3. What deployment issue can happen when a static app is hosted under `/app/`?
4. Why can stale cache be confusing after an upgrade?

### Answers

1. Worker script, core/WebAssembly engine files, and language trained data.
2. Tesseract.js can select a build suitable for the current runtime/device, helping performance and compatibility.
3. Hardcoded root paths such as `/ocr-assets/...` may point outside the app's base path; use correct deployed paths and test production.
4. Cached resources may not match the JavaScript wrapper or core version, causing failures that appear unrelated to the upgrade.

## Challenge: create an asset deployment checklist

Write a deployment checklist for hosting OCR assets locally. Include version matching, path/base URL verification, gzip behavior, caching, and one production test.

### Example answer

```text
[ ] Pin the Tesseract.js package version.
[ ] Copy matching worker/core/language assets from the documented release.
[ ] Configure workerPath, corePath (directory), and langPath (no trailing slash).
[ ] Set gzip to match the language files actually hosted.
[ ] Verify requests return the expected files at the production base path.
[ ] Test a complete OCR run after a clean cache and a warm cache.
[ ] Confirm offline/restricted-network behavior if the product promises it.
```

## Key takeaways

- A JavaScript import and OCR asset loading are separate stages.
- Worker, core, and language files must be available and version-compatible.
- Custom paths should be tested at the real production base URL.
- Change cache and gzip settings only with an explicit deployment need.

## References

- [Tesseract.js local installation guide](https://github.com/naptha/tesseract.js/blob/master/docs/local-installation.md)
- [Tesseract.js API: worker options](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
