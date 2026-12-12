# Chapter 030: Accessibility, User Feedback, and Responsive UI

## Goals

Design an OCR experience that works with keyboards and assistive technology, communicates progress without noise, and lets users inspect and correct the result.

## Make the whole workflow understandable

Users need to know what input is accepted, when work is running, whether it succeeded, and how to fix an error. A visual spinner by itself is not enough. Give each control a visible label and make the current state available as text.

```html
<label for="ocr-image">Choose a JPG or PNG image</label>
<input id="ocr-image" type="file" accept="image/jpeg,image/png">
<button id="start-ocr" type="button" disabled>Recognize text</button>
<label for="ocr-progress">Recognition progress</label>
<progress id="ocr-progress" max="100" value="0"></progress>
<p id="ocr-status" role="status" aria-live="polite">Choose an image to begin.</p>
<label for="ocr-text">Extracted text (review and edit)</label>
<textarea id="ocr-text" rows="10"></textarea>
```

Use native inputs and buttons where possible. Preserve visible keyboard focus. Drag-and-drop can supplement a file picker, but it should not be the only way to select an image.

## Communicate progress at a useful pace

The worker logger may fire often. Update the visual progress bar as needed, but avoid announcing every tiny percentage change in an `aria-live` region. Announce meaningful phases such as “Loading language data,” “Reading image,” “Recognition finished,” and “Could not start OCR.” Consider throttling announcements and do not promise an exact remaining time unless you have reliable measurements.

When work takes long, keep the controls and status visible. If cancel is not supported by the current flow, do not show a misleading Cancel button. A Stop action can close the OCR session and terminate its worker; communicate that it stops the operation rather than merely hiding the spinner.

## Let users review and edit

OCR output is a draft. Display the source image near the text when possible, allow edits, and provide copy/download actions with clear labels. Keep the original OCR result separate from user-corrected text if auditability matters. Do not make color the only signal for low confidence; use text or an icon with an accessible label.

For complex documents, use structured output to let a user select a low-confidence word and navigate to its image region. Preserve keyboard alternatives for any click-on-image interactions.

## Responsive layout and large images

Phone users may scan documents with a camera; desktop users may upload large scans. Keep the preview responsive with its aspect ratio preserved and avoid displaying the full-resolution image at its natural size on a small screen. Do not decode several giant canvases simultaneously. Give users a clear way to replace the selected file and retry.

## Accessible status handling in JavaScript

```js
function announceStage(status, progress) {
  const percent = Math.round(progress * 100);
  progressBar.value = percent;
  progressBar.setAttribute('aria-valuetext', `${status}, ${percent}%`);

  if (status !== lastAnnouncedStage) {
    statusText.textContent = status;
    lastAnnouncedStage = status;
  }
}
```

The element's accessible name should still be provided by its `<label>`. This example announces stage changes while keeping the visual bar current. Test with actual assistive technology; different screen readers can announce native progress elements differently.

## Errors should preserve user work

If OCR fails, keep the selected file and any text the user has already edited. Say what they can do next: check the image, choose another language, or retry after a connection problem. Avoid replacing the entire page with a technical stack trace. Keyboard focus should move to an error summary only when necessary and should not jump unexpectedly on every progress update.

## Exercises

1. Why should a file picker remain when the page also supports drag-and-drop?
2. Why can an `aria-live` message on every percent update be disruptive?
3. Should the OCR result normally be editable? Why?
4. What is a better error message than “Error 500” for a user who chose a corrupted image?

### Answers

1. It is a standard keyboard-accessible and assistive-technology-friendly way to provide the file.
2. Frequent repeated announcements can overwhelm users and make status difficult to follow; announce meaningful phases instead.
3. Yes, because OCR can make mistakes and the person should be able to correct text before using it.
4. “We could not read this image. Try another image or export it again as PNG/JPEG.” Keep technical details in developer logs.

## Challenge: review-ready OCR panel

Design a responsive panel with a labeled file input, a status region, a progress bar, an image preview, an editable text area, and a retry path. Ensure keyboard users can reach every control and that the preview has useful alternative text.

### Example solution checklist

```text
[x] Visible label for file input and text editor
[x] Keyboard focus indicator and standard buttons
[x] Drop zone is optional; file input still works
[x] Status announces stage changes without flooding
[x] Progress has a label and text alternative
[x] Preview has alt text and preserves aspect ratio
[x] Extracted text is editable and shown as text
[x] Failure preserves selected image and allows retry
```

## Key takeaways

- Build for keyboard access and assistive technology from the start.
- Announce meaningful status changes and provide accessible progress text.
- Treat OCR output as editable draft content and keep the source image available.
- Preserve user work and offer clear next steps after an error.

## References

- [WAI-ARIA: status role](https://www.w3.org/TR/wai-aria-1.2/#status)
- [MDN: progress element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/progress)
- [W3C Web Accessibility Initiative](https://www.w3.org/WAI/)
