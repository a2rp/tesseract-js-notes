# Chapter 004: Prerequisites: JavaScript and Project Basics

## Goals

This chapter gives you just enough JavaScript project knowledge to understand the next Tesseract.js examples: modules, packages, asynchronous code, errors, and file inputs.

## A small project is easier to learn from

Keep experiments in a separate folder rather than inside a production app. A basic Node project can start like this:

```powershell
mkdir ocr-playground
cd ocr-playground
npm init -y
npm install tesseract.js
```

`npm init -y` creates a `package.json`, which records project metadata and dependencies. `npm install` also creates a lockfile. Commit both `package.json` and the lockfile in a real project so teammates install compatible dependency versions. Do not commit `node_modules`; it is recreated by `npm install`.

If you use `import` statements in Node.js, configure the project for ES modules. For example, add `"type": "module"` to the top level of `package.json`:

```json
{
  "name": "ocr-playground",
  "private": true,
  "type": "module",
  "scripts": { "start": "node read-image.js" },
  "dependencies": { "tesseract.js": "^7.0.0" }
}
```

In a learning project, the version range shown is illustrative. Keep the lockfile, and use a version range consistent with your team's update policy. The upstream v7 release requires Node.js 16 or newer; check the release notes and your environment before installing.

## Modules: where functions come from

An ES module imports a function from a package:

```js
import { createWorker } from 'tesseract.js';
```

The braces mean “import the named export called `createWorker`.” The function creates the OCR worker. In older CommonJS Node programs, code may use `require`; do not mix module styles without understanding the project configuration.

## Asynchronous work: promises and `await`

Loading a worker and recognizing an image take time. JavaScript represents work that finishes later with a **Promise**. `await` pauses the current `async` function until the promise resolves, without blocking the entire browser event loop in the way a long synchronous loop would.

```js
async function readOneImage(worker, imagePath) {
  const result = await worker.recognize(imagePath);
  return result.data.text;
}
```

Because the function uses `await`, it is declared `async` and returns a promise itself. Callers can also use `await`:

```js
const text = await readOneImage(worker, './sample.png');
console.log(text);
```

In a browser UI, `await` does not mean the interface can ignore loading states. Tell the user that work is happening, and handle failures with `try`/`catch`.

## `try`, `catch`, and `finally`

Use `try` for work that can fail, `catch` to handle or report errors, and `finally` for cleanup that must happen in either case:

```js
let worker;
try {
  worker = await createWorker('eng');
  const { data } = await worker.recognize('./sample.png');
  console.log(data.text);
} catch (error) {
  console.error('OCR could not finish:', error);
} finally {
  if (worker) await worker.terminate();
}
```

This structure prevents a failed recognition from skipping worker cleanup. Do not show raw internal stack traces to end users; log useful diagnostics in development and show a clear, safe message in the interface.

## Paths and browser files are different

In Node.js, a string such as `'./sample.png'` is a path resolved by the process. In a browser, users usually choose a `File` from an `<input type="file">`, or the app uses a `Blob`, an image element, or a canvas. A browser path string like `C:\Users\...\sample.png` is not a safe way to access a user's disk; browsers intentionally restrict that access.

Browser example:

```js
const input = document.querySelector('#image-file');
const file = input.files[0];
if (!file) throw new Error('Choose an image first.');
const { data } = await worker.recognize(file);
console.log(data.text);
```

This snippet assumes the page has an input with `id="image-file"` and that the code runs after the user chooses a file. File validation and user-facing errors are covered later.

## Naming and scope

Use names that tell you what a value contains: `worker`, `imageFile`, `result`, and `recognizedText` are easier to follow than `w`, `x`, or `a`. Keep one concern per function. For example, separate “validate the file,” “run recognition,” and “render text” so a UI change does not alter OCR handling by accident.

## Exercises

1. Why do `createWorker` and `worker.recognize` use `await`?
2. What belongs in a `finally` block when using a Tesseract.js worker?
3. Why cannot a browser program normally read `C:\\docs\\scan.png` just because that string exists?
4. Which files should a team usually commit so another developer can install the same dependency tree?

### Answers

1. They return promises because worker setup and image recognition take time. `await` lets your code continue after each operation completes and lets errors flow into `catch`.
2. `await worker.terminate()` so cleanup happens after success or failure. If worker creation itself can fail, first check whether the variable was assigned.
3. Browsers sandbox file access. A user must explicitly choose or provide a file through an allowed browser API; a local path string does not grant permission to read disk contents.
4. Commit `package.json` and the package manager's lockfile, such as `package-lock.json`; do not commit the generated `node_modules` folder.

## Challenge: add one reusable function

Write a function `recognizeText(worker, image)` that returns plain text, then add a caller that catches errors. The function must not terminate a worker it did not create; worker ownership belongs to the caller.

### One solution

```js
async function recognizeText(worker, image) {
  const { data } = await worker.recognize(image);
  return data.text;
}

try {
  const text = await recognizeText(worker, './sample.png');
  console.log(text);
} catch (error) {
  console.error('Recognition failed:', error.message);
}
```

The caller owns the worker and should terminate it in its own `finally` block. This avoids a helper unexpectedly destroying a worker that the caller wants to reuse.

## Key takeaways

- `package.json` and a lockfile describe and reproduce project dependencies.
- Tesseract.js operations are asynchronous; use `await` and handle errors.
- Put worker termination in cleanup logic and be clear about who owns a worker.
- Node paths and browser-selected `File` objects are different kinds of input.

## References

- [Tesseract.js installation and Node.js requirements](https://github.com/naptha/tesseract.js)
- [Node.js ES modules](https://nodejs.org/api/esm.html)
- [MDN: Using files from web applications](https://developer.mozilla.org/en-US/docs/Web/API/File_API/Using_files_from_web_applications)
