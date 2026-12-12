# Chapter 037: Capstone — Document OCR Workflow

## Project brief

Build a small document intake workflow that accepts image files, validates them, recognizes text, lets a person review/correct the result, and exports an approved text record. Treat OCR as a draft stage. Do not silently make a financial, legal, identity, or medical decision from the machine output.

## Requirements

The capstone should:

1. accept JPEG/PNG/WebP files within size and dimension limits;
2. preview the original image and preserve it until the user confirms or discards it;
3. let the user choose a supported language from a fixed list;
4. create one worker per language/session, show status, and clean it up;
5. handle empty results and operational errors separately;
6. show editable text alongside the source image;
7. allow explicit export after review;
8. avoid logging document images or recognized private text;
9. include a small fixture set and production smoke test.

## Model the stages

```text
select -> validate -> preview -> prepare worker -> recognize -> review/edit
      -> validate required fields -> user confirms -> export -> clear/cleanup
```

Keep each stage separate. If a user chooses a new file after reviewing the old one, clear or explicitly preserve the prior text—do not accidentally pair text from one image with another image.

## Define a language allowlist

```js
const supportedLanguages = {
  English: 'eng',
  French: 'fra',
  Spanish: 'spa',
};

function getLanguageCode(label) {
  const code = supportedLanguages[label];
  if (!code) throw new Error('Choose a supported language.');
  return code;
}
```

The allowlist keeps user input separate from asset paths and makes supported choices explicit. If the user changes the language, reinitialize/replace the worker only when no job is active.

## Separate the OCR service

```js
import { createWorker } from 'tesseract.js';

export async function createOcrSession(languageCode, onStatus = () => {}) {
  const worker = await createWorker(languageCode, undefined, {
    logger: ({ status, progress }) => onStatus({ status, progress }),
  });
  let closed = false;

  return {
    async recognize(image) {
      if (closed) throw new Error('OCR session is closed.');
      const { data } = await worker.recognize(image);
      return {
        text: data.text,
        confidence: data.confidence,
      };
    },
    async close() {
      if (closed) return;
      closed = true;
      await worker.terminate();
    },
  };
}
```

This service owns its worker and exposes an explicit `close` method. The UI owns the session and calls `close` when the workflow ends. If worker setup rejects, no session is returned; the UI should show a startup error and allow a retry.

## Review and field validation

The editable text is not yet approved data. If the application needs a value such as a date or invoice number, extract it from the corrected text and validate its syntax. Show which source text produced the field and let the person correct it. Confidence can prioritize review, but it is not a correctness guarantee.

Store separate fields for `originalOcrText`, `reviewedText`, and `confirmedAt` if auditability is required. Apply data minimization and retention rules; do not store everything merely because it is easy.

## Test plan

- Unit test file validation and language allowlist.
- Mock the OCR session to test loading, success, empty, and failure UI.
- Test cleanup after closing the page and after a job failure.
- Run real OCR on known fixtures in the languages supported.
- Test an unreadable image, a rotated photo, a large image, and a slow network.
- Build and serve the production bundle under its real base path.
- Verify accessibility with keyboard navigation and a screen reader.
- Confirm logs and exports do not accidentally include data the user did not approve.

## Exercises

1. Why keep OCR text separate from reviewed text?
2. Which function owns the worker in the service example?
3. Why should language labels map to fixed codes?
4. What should happen if worker creation fails?

### Answers

1. It preserves the machine's original hypothesis and the human-corrected value as distinct facts, which helps auditing and avoids overwriting the source.
2. `createOcrSession` creates and owns it; the returned session exposes `close`, which the caller must invoke.
3. It limits the supported choices and prevents arbitrary strings from becoming asset paths or unsupported model requests.
4. Show a startup-specific message, keep the file available, and allow a deliberate retry. Since no session was returned, there is no worker object to close.

## Challenge: complete the workflow

Implement the requirements above for a one-image form. Add a “Confirm and export” button that stays disabled until the user reviews/edits text and confirms. Make a checklist for clearing the image, text, object URL, and worker after completion.

### Example solution outline

Validate the file before preview; create an object URL and revoke it on replacement/clear. Create a session using the selected language, show logger status, and call `session.recognize(file)`. Place returned text into an editable textarea, mark the result as unreviewed, and enable confirmation only after user interaction. Validate required fields from the edited text, require explicit confirmation, then export a JSON object containing only approved fields. In cleanup, close the OCR session, revoke the URL, clear transient state, and reset controls.

## Capstone review rubric

```text
Correctness: the app separates empty output from errors and validates data
Lifecycle: worker, object URL, and temporary page resources are cleaned up
Usability: progress, retry, keyboard flow, and editable review are clear
Security: files/text are treated as untrusted; limits and privacy are explicit
Quality: representative tests and production asset checks pass
```

## Key takeaways

- A reliable OCR product is a workflow around recognition, not just one API call.
- Keep image, raw OCR output, corrected text, and confirmed data distinct.
- Give each worker a clear owner and cleanup path.
- Require user review and production-quality tests before trusting extracted fields.

## References

- [Tesseract.js API](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Tesseract.js workers vs. schedulers](https://github.com/naptha/tesseract.js/blob/master/docs/workers_vs_schedulers.md)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
