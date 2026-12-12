# Chapter 022: Using Tesseract.js in Node.js

## Goals

Run OCR in a Node.js script, resolve image paths reliably, process a group of files, and understand server-side resource responsibilities.

## Node.js setup

Install Tesseract.js in the project and use a supported Node.js version. The current upstream v7 README requires Node.js 16 or newer; select a currently maintained runtime and verify the package compatibility before deployment.

```sh
npm install tesseract.js
```

Use ES modules (`"type": "module"` in `package.json`) or adapt imports to the module system your project uses. Avoid mixing `require` and `import` without checking the package's exports and your Node configuration.

## Resolve paths relative to the script

`'./sample.png'` is resolved from the process's current working directory, which can differ depending on where the command was launched. If you want a path relative to the JavaScript file itself, use `import.meta.url`:

```js
import { fileURLToPath } from 'node:url';
import { dirname, join } from 'node:path';
import { createWorker } from 'tesseract.js';

const here = dirname(fileURLToPath(import.meta.url));
const imagePath = join(here, 'samples', 'receipt.png');

const worker = await createWorker('eng');
try {
  const { data } = await worker.recognize(imagePath);
  console.log(data.text);
} finally {
  await worker.terminate();
}
```

This makes the sample path predictable when the script is run from another directory. For user-supplied paths, validate that the application is allowed to access the target and do not construct arbitrary paths from untrusted input.

## Use a Buffer when bytes are already loaded

```js
import { readFile } from 'node:fs/promises';
import { createWorker } from 'tesseract.js';

const image = await readFile('./samples/label.png');
const worker = await createWorker('eng');
try {
  const { data } = await worker.recognize(image);
  console.log(data.text);
} finally {
  await worker.terminate();
}
```

Use a buffer when another part of the program already has the image bytes. Do not read huge uploads into memory before enforcing limits. A compressed JPEG expands to a decoded pixel buffer during processing, so peak memory can be much larger than the file size.

## Process a small batch

```js
const files = ['./samples/a.png', './samples/b.png', './samples/c.png'];
const worker = await createWorker('eng');
const results = [];
try {
  for (const file of files) {
    const { data } = await worker.recognize(file);
    results.push({ file, text: data.text });
  }
} finally {
  await worker.terminate();
}

for (const result of results) {
  console.log(`--- ${result.file} ---\n${result.text}`);
}
```

This sequential loop is easy to reason about and reuses one worker. For a large batch, do not load all original images and all results into memory unless needed. Stream the file list, write results incrementally, and decide how to record individual failures. Parallel processing is covered later with schedulers and bounded concurrency.

## Add a command-line interface carefully

A small CLI can accept an image path from `process.argv`, but check that an argument exists and handle errors. Avoid printing OCR text to logs if the image can contain private data. For batch automation, consider writing to a file with restrictive permissions rather than mixing results into terminal logs.

## Node-specific operational concerns

- Limit input byte size and image dimensions.
- Keep concurrency bounded to fit CPU and memory limits.
- Configure worker/language asset paths if network access is unavailable or disallowed.
- Define how uploaded originals and recognized text are stored and deleted.
- Catch failures at the job boundary so one malformed file does not crash a long-running service.
- Monitor startup time separately from recognition time.

## Exercises

1. Why can `./sample.png` refer to a different file depending on how a script is started?
2. What does `fileURLToPath(import.meta.url)` help with?
3. Why should a server limit dimensions as well as compressed upload bytes?
4. What is one advantage of a sequential loop for a beginner batch job?

### Answers

1. Relative paths are resolved from the current working directory, which changes based on the launch location.
2. It converts the module URL into a filesystem path, allowing you to build a path relative to the script file.
3. Large images decode to many pixels and can consume substantial memory/CPU even if their compressed file is small.
4. It reuses one worker while keeping processing predictable and bounded; it avoids accidentally launching many expensive jobs at once.

## Challenge: write a small Node OCR CLI

Create a script that accepts one image path, prints usage when no path is provided, recognizes text using an English worker, and always terminates the worker. Set a nonzero process exit code on operational failure.

### One solution

```js
import { createWorker } from 'tesseract.js';

const imagePath = process.argv[2];
if (!imagePath) {
  console.error('Usage: node read-image.js <image-path>');
  process.exitCode = 2;
} else {
  let worker;
  try {
    worker = await createWorker('eng');
    const { data } = await worker.recognize(imagePath);
    console.log(data.text);
  } catch (error) {
    console.error('OCR failed:', error.message);
    process.exitCode = 1;
  } finally {
    if (worker) await worker.terminate();
  }
}
```

In production, add file validation and avoid exposing private OCR output in shared logs.

## Key takeaways

- Node.js can recognize paths and buffers; resolve paths deliberately.
- Reuse workers for sequential jobs and terminate them reliably.
- Bound image dimensions, memory, concurrency, and data retention on servers.
- Tesseract.js v7's documented minimum is Node.js 16; verify your deployed runtime.

## References

- [Tesseract.js official README and Node.js setup](https://github.com/naptha/tesseract.js)
- [Tesseract.js API](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Node.js URL and path APIs](https://nodejs.org/api/url.html#urlfileurltopathurl-options)
