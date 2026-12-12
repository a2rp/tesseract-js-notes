# Chapter 021: Camera Capture and Live Image Workflows

## Goals

Ask for camera access responsibly, capture a still frame for OCR, and release camera resources when the user is done.

## A camera stream is not an image file

The browser camera API provides a live `MediaStream`. Tesseract.js can accept an `HTMLVideoElement` in supported environments, but recognizing every video frame is usually wasteful. OCR is computationally expensive; for most applications, let the user aim the camera and capture a still image when the text is in focus.

Camera access requires permission and a secure context such as HTTPS or localhost. Ask only after the user requests camera scanning, explain why, and provide a file-upload alternative. If permission is denied, the app should remain usable.

## Minimal camera markup

```html
<video id="camera" autoplay playsinline muted></video>
<button id="start-camera" type="button">Start camera</button>
<button id="capture" type="button" disabled>Capture image</button>
<button id="stop-camera" type="button" disabled>Stop camera</button>
<canvas id="snapshot" hidden></canvas>
<p id="camera-status" role="status" aria-live="polite"></p>
```

`playsinline` helps prevent unwanted fullscreen playback on some mobile browsers. `muted` avoids audio playback and is commonly used to allow autoplay of the camera preview.

## Start, capture, and stop

```js
const video = document.querySelector('#camera');
const canvas = document.querySelector('#snapshot');
const captureButton = document.querySelector('#capture');
const stopButton = document.querySelector('#stop-camera');
const status = document.querySelector('#camera-status');
let stream;

async function startCamera() {
  try {
    stream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: { ideal: 'environment' } },
      audio: false,
    });
    video.srcObject = stream;
    await video.play();
    captureButton.disabled = false;
    stopButton.disabled = false;
    status.textContent = 'Camera ready. Hold the page steady and capture.';
  } catch (error) {
    status.textContent = 'Camera is unavailable. Choose an image file instead.';
    console.error(error);
  }
}

function captureFrame() {
  if (!video.videoWidth || !video.videoHeight) {
    throw new Error('Wait for the camera image to appear first.');
  }
  canvas.width = video.videoWidth;
  canvas.height = video.videoHeight;
  const context = canvas.getContext('2d');
  if (!context) throw new Error('Canvas is not available.');
  context.drawImage(video, 0, 0, canvas.width, canvas.height);
  return canvas;
}

function stopCamera() {
  stream?.getTracks().forEach((track) => track.stop());
  stream = undefined;
  video.srcObject = null;
  captureButton.disabled = true;
  stopButton.disabled = true;
  status.textContent = 'Camera stopped.';
}
```

Wire buttons to these functions, then pass the captured canvas to OCR:

```js
const snapshot = captureFrame();
const { data } = await worker.recognize(snapshot);
result.textContent = data.text;
```

Use `video.videoWidth` and `video.videoHeight`, not the CSS display size, so the snapshot uses the camera frame's pixel dimensions. For a production app, show a retake/review step and keep the capture visible while OCR runs.

## Always stop tracks

Hiding the video element does not stop the camera. Call `track.stop()` on every track when the user stops scanning, navigates away, or the component is removed. Handle permission errors and browsers without `navigator.mediaDevices`. Camera use should be visible and initiated by user intent; do not keep it running in the background without a clear reason.

## Why not OCR every frame?

Running recognition repeatedly on a live video can consume CPU, drain battery, heat a phone, and produce duplicate or unstable results. If a product truly requires continuous recognition, sample frames at a controlled interval, avoid scheduling a new job while the previous one is still running, and test battery/performance on real devices. Consider image-change detection before OCR.

## Exercises

1. Why does `captureFrame` use `video.videoWidth` instead of the CSS width?
2. What API call releases the camera after use?
3. Why is continuous OCR on every frame often a poor default?
4. What should the interface do if the user denies camera permission?

### Answers

1. The intrinsic video dimensions reflect the camera image resolution; CSS dimensions only control how large the preview appears.
2. Stop every media track with `stream.getTracks().forEach(track => track.stop())` and clear `video.srcObject`.
3. It can consume significant CPU/battery and repeatedly process nearly identical frames, while producing flickering text.
4. Explain that camera access is unavailable and offer an alternative such as selecting an image file.

## Challenge: build a scan-once flow

Add a “Capture and read” action that takes one still frame, runs OCR once, displays progress and editable text, then leaves the camera stream running only until the user presses Stop. Make sure Stop works even after OCR fails.

### One solution outline

Keep the stream in a variable owned by the scanner view. On capture, draw one frame to the canvas and await `worker.recognize(canvas)` inside `try/catch/finally`. Do not call `stopCamera` only in the OCR success path; connect it to a separate Stop button and view cleanup. Permit users to retake or select a file if the image is blurry.

## Key takeaways

- Camera access requires permission and a secure context.
- Capture a still canvas for normal OCR workflows instead of processing every frame.
- Use intrinsic video dimensions and stop all camera tracks during cleanup.
- Provide clear camera state, an alternative input, and a review step.

## References

- [MDN: `getUserMedia`](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)
- [MDN: MediaStreamTrack.stop](https://developer.mozilla.org/en-US/docs/Web/API/MediaStreamTrack/stop)
- [Tesseract.js supported image inputs](https://github.com/naptha/tesseract.js/blob/master/docs/image-format.md)
