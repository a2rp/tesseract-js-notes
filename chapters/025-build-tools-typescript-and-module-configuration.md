# Chapter 025: Build Tools, TypeScript, and Module Configuration

## Goals

Use Tesseract.js in a modern module build, rely on the library's type definitions, and diagnose errors caused by bundler or worker asset configuration.

## Import the package through the bundler

In an ESM-based browser app, install the package and import it normally:

```ts
import { createWorker } from 'tesseract.js';

const worker = await createWorker('eng');
```

Do not manually copy internals from `node_modules` into your source. The package and bundler determine how the JavaScript entry point is resolved. For a production site, worker/core asset paths still need to be available at runtime; successful type-checking does not prove those URLs will load.

## Let TypeScript infer worker and result types

The package ships type information. Start by letting the installed version infer types:

```ts
import { createWorker } from 'tesseract.js';

async function readText(image: File): Promise<string> {
  const worker = await createWorker('eng');
  try {
    const result = await worker.recognize(image);
    return result.data.text;
  } finally {
    await worker.terminate();
  }
}
```

If you request `blocks: true`, check whether the result type reflects the chosen output flags in your installed version. Avoid declaring `data.blocks` as `any` just to silence a compiler; that removes useful checks precisely where the result structure varies by version.

## Narrow DOM input types

DOM selectors return generic elements or `null`; check them before using file properties:

```ts
const input = document.querySelector<HTMLInputElement>('#image-file');
if (!input) throw new Error('Image input is missing from the page.');

const file = input.files?.item(0);
if (!file) throw new Error('Choose an image first.');
const text = await readText(file);
```

`File` is a browser type. A Node.js project uses different input types, such as a `Buffer`; do not reuse a browser-only type declaration in a server script.

## Keep project module settings consistent

The bundler, `package.json`, and TypeScript compiler should agree about module format and resolution. Vite's TypeScript templates usually provide a suitable base configuration. If you configure manually, use the official bundler and TypeScript documentation for your chosen target rather than copying a `tsconfig` from a different toolchain. Check:

- whether the app runs in a browser or Node;
- whether dependencies are bundled or externalized;
- whether the build target supports the syntax used;
- whether worker scripts and WebAssembly assets are emitted/copied correctly;
- whether production uses a base path different from `/`.

## Type-check, build, and run

Use separate checks:

```sh
npx tsc --noEmit
npm run build
npm run preview
```

The exact scripts depend on your starter. Type-check catches incompatible types; build catches bundler issues; preview/load testing catches runtime asset and network failures. Test an actual OCR job in the built app, not just a successful import.

## Avoid untyped escape hatches

If TypeScript reports an error, inspect the installed package version and its definitions first. A cast such as `as any` can hide a version mismatch, wrong option name, or invalid input type. Add a narrow adapter type only when the runtime behavior is understood and the package's public type is genuinely incomplete. Document the reason and test the behavior.

## Exercises

1. Does a successful TypeScript check prove the OCR worker file loads in production?
2. Why should you check for `null` from `querySelector` before reading `files`?
3. Which input is normally used in a browser: `File` or Node.js `Buffer`?
4. Why is `as any` a poor first response to a type error?

### Answers

1. No. Type-checking does not fetch runtime assets; also build and run the production output under its actual hosting path.
2. The selector may not find the element, and `querySelector` can return `null`; checking it prevents a runtime error and produces a clear message.
3. A browser-selected `File` (or other supported browser image-like input).
4. It suppresses type safety and can hide wrong API usage or version mismatch instead of fixing the cause.

## Challenge: add a typed file handler

Create a TypeScript function that accepts an `HTMLInputElement`, returns the selected `File`, and throws a clear error if no file is selected. Pass that file into your typed `readText` helper.

### One solution

```ts
function requireSelectedFile(input: HTMLInputElement): File {
  const file = input.files?.item(0);
  if (!file) throw new Error('Choose an image before starting OCR.');
  return file;
}

const input = document.querySelector<HTMLInputElement>('#image-file');
if (!input) throw new Error('Image input is missing.');
const text = await readText(requireSelectedFile(input));
```

For an accessible app, display the error in the interface rather than letting it become an unhandled exception.

## Key takeaways

- Use package imports and the installed package's type definitions.
- Keep browser and Node input types distinct.
- Type-checking, bundling, and runtime asset loading are separate checks.
- Investigate type errors before using broad casts.

## References

- [Tesseract.js package and API](https://github.com/naptha/tesseract.js)
- [TypeScript module resolution](https://www.typescriptlang.org/docs/handbook/modules/reference.html)
- [Vite guide](https://vite.dev/guide/)
