# Chapter 005: Installation and Project Setup

## Goals

Install Tesseract.js in a small project, start a local development server, and understand which pieces are loaded when OCR runs.

## Check your tools first

Tesseract.js v7 requires Node.js 16 or newer according to the upstream project README. Use a supported, maintained Node.js release for new work, and check compatibility against the version you actually deploy. Confirm versions in a terminal:

```sh
node --version
npm --version
```

If either command is missing, install Node.js from the official Node.js website and restart the terminal. Avoid downloading runtime installers from untrusted mirrors.

## Option A: a Node.js learning project

Create a folder and install the package:

```sh
mkdir tesseract-playground
cd tesseract-playground
npm init -y
npm install tesseract.js
```

For an ES module project, add `"type": "module"` to `package.json`. Create `read-image.js`:

```js
import { createWorker } from 'tesseract.js';

async function main() {
  const worker = await createWorker('eng');
  try {
    const { data: { text } } = await worker.recognize('./sample.png');
    console.log(text);
  } finally {
    await worker.terminate();
  }
}

main().catch((error) => {
  console.error('OCR setup or recognition failed:', error);
  process.exitCode = 1;
});
```

Put a supported image at `sample.png` in the project root and run `node read-image.js`. On first use, the library may need to load the OCR engine and language data, so the first run can be slower than later runs. Network access or local asset configuration may be required depending on the environment.

## Option B: a browser project with Vite

Vite gives a small development server and a bundler for browser modules:

```sh
npm create vite@latest tesseract-browser -- --template vanilla
cd tesseract-browser
npm install
npm install tesseract.js
npm run dev
```

In a Vite JavaScript template, import the package from a module such as `src/main.js`:

```js
import { createWorker } from 'tesseract.js';

console.log(typeof createWorker); // "function" when the package is installed correctly
```

This simple check confirms that the bundler resolved the package. It does not run OCR yet. The next chapter will connect a worker to a real image. Keep large OCR work out of a synchronous click handler; use an async function and display a loading state.

## What gets installed and loaded?

The npm dependency contains the JavaScript wrapper. During worker setup, Tesseract.js also needs its WebAssembly core and language data. By default, some assets may be downloaded from configured remote locations. That means a package install succeeding does not guarantee OCR can run in a fully offline environment. Offline deployments need deliberate asset hosting/configuration; see the later asset-path chapter and official local installation guide.

Think of the flow as:

```text
npm package -> application code -> worker setup -> OCR core + language data -> recognition
```

Keep package code, OCR core assets, and language-data files conceptually separate. This helps diagnose whether a failure comes from module resolution, worker creation, asset loading, or image recognition.

## Verify the installation without guessing

1. Run `npm install` and check its exit status.
2. Confirm `tesseract.js` appears in dependencies in `package.json`.
3. Run the module import check in the project context.
4. For a full test, use the smallest valid image and a simple script, then confirm worker cleanup runs.
5. Keep the lockfile under version control so CI and teammates use a reproducible dependency tree.

Do not treat a successful `npm install` as proof that a production build can find worker files and language data. Test the built output under the same hosting path and network policy you plan to use.

## Common setup mistakes

- Running `npm install` in the parent folder instead of the application folder.
- Forgetting to mark a Node project as an ES module while using `import`.
- Copying a browser import into plain Node code without checking module configuration.
- Assuming remote language data is automatically available offline.
- Ignoring the version requirement or using an outdated tutorial without checking API changes.
- Testing only the development server and never testing the production build.

## Exercises

1. Which command installs Tesseract.js as a project dependency?
2. What does adding `"type": "module"` allow in a Node project?
3. Why might OCR fail on an airplane with no network even after the npm package installed successfully?
4. Give two reasons to test a production build in addition to the development server.

### Answers

1. `npm install tesseract.js` (or the equivalent package-manager command).
2. It tells Node.js to interpret `.js` files in that package scope as ES modules, enabling syntax such as `import` and `export`.
3. The OCR core or language data may still be configured to load from a remote URL. Offline use requires those assets to be hosted locally and configured correctly.
4. Bundled worker/asset URLs can differ from development paths, and production hosting may use a subpath or stricter content/network policies. A production build catches these deployment-specific problems.

## Challenge: make a reproducible project note

Create either the Node or Vite project, install Tesseract.js, and write down: Node version, package version, package manager, install command, whether your first run needed network access, and the exact import that worked.

### Sample answer

```text
Runtime: Node 20.x
Package: tesseract.js 7.x (record exact value from package-lock.json)
Package manager: npm
Install: npm install tesseract.js
Module mode: ES modules via "type": "module"
Import: import { createWorker } from 'tesseract.js';
Network: first OCR run loaded configured engine/language assets
```

Use your actual installed versions in your own note; the sample is a format, not a substitute for checking `package-lock.json`.

## Key takeaways

- Install the package inside the project that will use it.
- Match the module syntax to Node/bundler configuration.
- Worker code, WebAssembly core assets, and language data are separate setup concerns.
- Test a full recognition and a production build before calling setup complete.

## References

- [Tesseract.js installation and requirements](https://github.com/naptha/tesseract.js)
- [Tesseract.js local installation and asset paths](https://github.com/naptha/tesseract.js/blob/master/docs/local-installation.md)
- [Vite getting started](https://vite.dev/guide/)
- [Node.js downloads](https://nodejs.org/en/download)
