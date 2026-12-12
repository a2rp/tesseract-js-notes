# Chapter 010: Language Data and Language Codes

## Goals

Choose the right OCR language, understand how language data loads, and avoid common code and script mismatches.

## Language codes select trained data

Tesseract does not infer your intended language from a filename like `invoice-fr.png`. The worker needs language data for the text it should recognize. Common codes include `eng` for English, `fra` for French, `spa` for Spanish, `deu` for German, `hin` for Hindi, and `chi_sim` for Simplified Chinese. Codes must match the language data installed or downloaded by your configuration. Check the official trained-data source before assuming a code exists.

```js
const englishWorker = await createWorker('eng');
```

Loading language data is part of startup. A first run can take longer and use memory for the language model. If a product supports just a few languages, offer those explicitly rather than loading every language by default.

## Language is not the same thing as script

A **language** is what people speak and write; a **script** is the writing system. Many languages use the Latin script, while one language can have several writing conventions. Some languages share characters, and OCR can produce plausible-looking but incorrect words if the wrong model is selected. Choose the language based on the user's document or a reliable product setting, not by guessing from a partial OCR result.

If an image contains English and Hindi, the Hindi portion may use Devanagari or Romanized Hindi. The correct language data depends on the actual script and supported model. Transliteration is not a substitute for script recognition.

## Configure a worker with a language

```js
import { createWorker } from 'tesseract.js';

const worker = await createWorker('fra');
try {
  const { data } = await worker.recognize('./sample-french.png');
  console.log(data.text);
} finally {
  await worker.terminate();
}
```

When a worker is created with `'fra'`, it loads French recognition data. If you pass a code that has no matching trained-data file at the configured `langPath`, worker setup can fail. That is an initialization problem, distinct from a blurry image.

## Verify model availability and loading

The `langPath` option controls where language data is fetched from. The default source can change between library releases; avoid hardcoding a path copied from an old blog. Use official installation guidance for self-hosting or offline apps. When customizing `langPath`, ensure the expected trained-data files exist there and that your server sends them correctly. The `gzip` option must match how those files are stored; do not change it casually.

Keep a record of:

- the language code requested;
- the trained-data source and model variant;
- whether data is remote or locally hosted;
- the package version and cache policy.

That makes it much easier to diagnose a language-loading failure. Do not put `langPath` customizations into every recognition call; it is a worker setup concern.

## Language selection in a user interface

If users can choose the document language, represent choices as a fixed mapping instead of concatenating arbitrary text into an asset URL:

```js
const languageCodes = {
  English: 'eng',
  French: 'fra',
  Spanish: 'spa',
};

const code = languageCodes[select.value];
if (!code) throw new Error('Choose a supported language.');
const worker = await createWorker(code);
```

The map constrains input to codes your app intends to support. A later chapter covers multiple-language documents and their additional cost.

## Common language mistakes

- Using a display name such as `'English'` instead of the expected model code `'eng'`.
- Typing a code incorrectly or pointing to a language-data directory that does not contain it.
- Expecting OCR to translate a language; OCR recognizes text, it does not translate it.
- Loading a Latin-language model for text written in a different script.
- Assuming a model's availability means it will perform equally well on every font or document type.
- Treating OCR output as proof that a language was identified correctly.

## Exercises

1. What does `createWorker('eng')` select?
2. Why can a worker fail before it ever sees an image?
3. Does OCR automatically translate recognized French into English?
4. Why is a fixed language map safer than accepting a raw user string as the model code?

### Answers

1. The English (`eng`) trained language data for the worker.
2. It may not be able to load the requested language data or other worker assets. Initialization happens before `recognize` receives an image.
3. No. OCR recognizes text from pixels; translation is a separate feature and requires a translation system or service.
4. A map limits choices to codes the application has tested and can load, avoiding typos, unsupported codes, and arbitrary path construction.

## Challenge: make a small supported-language selector

Build a selector for English, French, and Spanish. Convert its visible label to the code above, create the worker with that code, recognize one image, and terminate it in `finally`.

### One solution

```js
const supported = { English: 'eng', French: 'fra', Spanish: 'spa' };
const label = languageSelect.value;
const code = supported[label];
if (!code) throw new Error('Select English, French, or Spanish.');

const worker = await createWorker(code);
try {
  const { data } = await worker.recognize(imageFile);
  result.textContent = data.text;
} finally {
  await worker.terminate();
}
```

In a reusable UI, account for the loading delay and consider reusing a worker if users process multiple images in the same selected language.

## Key takeaways

- Language codes select trained data; they are not translations or automatic language detection.
- Correct language and script matter as much as image quality.
- Language data is loaded during worker setup and affects startup, assets, and memory.
- Offer only tested choices and verify the trained-data path for offline/custom deployments.

## References

- [Tesseract.js official README](https://github.com/naptha/tesseract.js)
- [Tesseract.js API: `createWorker` and `langPath`](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract.js local installation](https://github.com/naptha/tesseract.js/blob/master/docs/local-installation.md)
