# Chapter 011: Recognizing Multiple Languages

## Goals

Configure more than one language when documents really mix languages, understand the tradeoffs, and choose a simpler approach when the document language is known.

## When multiple languages help

A bilingual form, a page with English headings and French body text, or a multilingual product label may need more than one trained model. Tesseract.js lets you provide multiple language codes when creating or reinitializing a worker. The official API accepts an array, for example `['eng', 'chi_sim']`.

```js
const worker = await createWorker(['eng', 'fra']);
try {
  const { data } = await worker.recognize('./bilingual-page.png');
  console.log(data.text);
} finally {
  await worker.terminate();
}
```

Use the exact language codes for the files available through your configured `langPath`. The engine receives the selected models together; this is not the same as running an automatic language-identification service first.

## More languages are not always better

Additional language data can increase initialization time, downloads, and memory use. If a page is entirely in one known language, configuring just that language is usually a better starting point. A larger combination may help when languages are truly mixed, but it can also make recognition less predictable for a particular dataset. Measure it on representative documents rather than assuming “more models” always improves output.

Consider these choices:

1. If the user knows the language, ask them and load one model.
2. If the input is genuinely mixed, use the smallest tested language set that covers it.
3. If languages occur in separate regions, crop the regions and recognize each with the appropriate model.
4. If the application must detect language automatically, treat detection as a separate step and test the full pipeline.

## Load and reuse the intended language set

The language set is worker configuration. A simple strategy is to create a worker for the selected language combination and reuse it for images with the same combination. If a user changes languages in an ongoing session, `worker.reinitialize` can reconfigure an existing worker, but this has setup cost and should be used only after checking the installed API/version. For many workflows, terminating the old worker and creating a clearly configured new one is easier to reason about.

```js
let worker = await createWorker(['eng', 'fra']);
try {
  const first = await worker.recognize('form-1.png');
  console.log(first.data.text);

  await worker.reinitialize(['eng', 'spa']);
  const second = await worker.recognize('form-2.png');
  console.log(second.data.text);
} finally {
  await worker.terminate();
}
```

Use the signature documented for your installed version; the `reinitialize` API may take additional engine/configuration parameters. Do not copy this example into a locked production application without checking its exact TypeScript definition. The key idea is that changing the worker language configuration is a deliberate initialization operation.

## Language order and confidence

The language list is not a user-visible priority guarantee. Do not rely on the order to force an ambiguous character into one language. Instead, choose models based on the document, improve the image, and review results. A recognized word may look plausible in more than one language; the application should not claim certainty based only on the output string.

If your interface knows that a field is a country code, account number, or date, validate the result with field-specific rules in your application. OCR language settings do not replace validation.

## Measure the tradeoff

For each candidate configuration, compare:

- worker startup time and asset bytes;
- peak memory on target devices;
- output accuracy on mixed-language samples;
- whether one language's characters are incorrectly substituted for another;
- how often a human reviewer must edit the result.

Save the test images and expected text. Otherwise, it is easy to mistake a configuration that worked on one screenshot for a general improvement.

## Exercises

1. A page is guaranteed to be in English. Should you load English and French “just in case”?
2. What are two costs of loading extra language data?
3. Does an array of languages perform a separate language-detection step first?
4. If the top half of a receipt is English and the bottom half is Spanish, name one approach to test.

### Answers

1. Usually no. Start with only English; load additional models only when real inputs require them and testing shows a benefit.
2. Larger downloads/startup time and higher memory use. Recognition behavior can also change, so output quality must be tested.
3. No. It configures recognition with the supplied models; automatic detection is a separate feature/step.
4. Test one worker configured for both languages against two crops processed with their corresponding language models. Compare accuracy, speed, and complexity on representative images.

## Challenge: choose a language policy

Design the language settings for an app that handles English receipts, French receipts, or occasional bilingual English/French receipts. State what the user selects, which worker configuration is created, and how you keep memory/startup reasonable.

### Example answer

> Ask the user to choose English, French, or bilingual before processing. Load `eng`, `fra`, or `['eng', 'fra']` as appropriate, then reuse that worker for the current batch. Terminate it when the batch view closes. Measure bilingual results separately; if bilingual recognition is consistently weaker, let the user choose per region or correct the output manually.

## Key takeaways

- Use a language array for genuinely multilingual documents.
- Extra models cost download/startup time and memory; they do not guarantee better output.
- Reuse a worker for a batch with the same language setup.
- Language selection and automatic language detection are different problems.

## References

- [Tesseract.js API: multiple language data](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract.js workers and schedulers](https://github.com/naptha/tesseract.js/blob/master/docs/workers_vs_schedulers.md)
