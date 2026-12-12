# Chapter 028: Queues, Concurrency, and Batch Processing

## Goals

Use a scheduler for a measured batch workload, bound the number of workers, and collect per-image results without overwhelming the device.

## Sequential worker or scheduler?

A single worker can process a batch sequentially and is the simplest design. A scheduler manages a pool of workers and a queue of jobs. It can assign work to an idle worker, which may improve throughput when several independent images need recognition. More workers also mean more CPU and memory use; parallelism is a tradeoff, not a free speed boost.

The official API suggests adding a worker to only one scheduler. A scheduler can report queue length and worker count, and `scheduler.terminate()` terminates its workers.

## Create a small bounded pool

```js
import { createScheduler, createWorker } from 'tesseract.js';

async function recognizeBatch(images, workerCount = 2) {
  const scheduler = createScheduler();
  try {
    for (let index = 0; index < workerCount; index += 1) {
      const worker = await createWorker('eng');
      scheduler.addWorker(worker);
    }

    const jobs = images.map((image) =>
      scheduler.addJob('recognize', image)
    );
    const settled = await Promise.allSettled(jobs);

    return settled.map((result, index) => {
      if (result.status === 'fulfilled') {
        return { image: images[index], ok: true, text: result.value.data.text };
      }
      return { image: images[index], ok: false, error: result.reason };
    });
  } finally {
    await scheduler.terminate();
  }
}
```

This creates exactly `workerCount` workers and waits for every submitted job to settle before cleanup. `Promise.allSettled` lets the batch report individual failures while preserving the order of the input array. Do not let `workerCount` come directly from an untrusted client without a hard limit; worker pools can consume substantial memory.

## Choose concurrency from measurements

Start with one worker. Measure a representative batch, then test two workers on the target hardware. Record total completion time, per-job latency, CPU, memory, and failure rate. A mobile phone may become less responsive with parallel OCR even if total batch throughput improves. On a server, coordinate concurrency with the number of incoming requests, not just workers per request.

## Queue length and backpressure

`scheduler.getQueueLen()` and `scheduler.getNumWorkers()` help inspect scheduler state. A long queue can be a reason to limit uploads, pause intake, or show “waiting” status. A queue that grows forever is not a concurrency solution; it is an overloaded system. Apply backpressure by limiting pending jobs and asking users to wait or submit a smaller batch.

```js
if (scheduler.getQueueLen() > 20) {
  showMessage('The OCR queue is full. Try a smaller batch.');
  return;
}
```

This is a simple guard for one process, not a distributed queue or exact capacity policy. Define limits based on measured resource use.

## Avoid accidental over-parallelism

Creating one worker for every selected image can multiply engine memory. Do not use `Promise.all(images.map(image => createWorker(...)))` for a large batch. Create a small reusable pool and let the scheduler distribute jobs. If your host uses multiple processes or app instances, account for their combined worker count.

## Exercises

1. When is a single sequential worker a good starting point?
2. What does a scheduler add beyond one worker?
3. Why use a fixed worker count instead of one worker per file?
4. What does `Promise.allSettled` let this example do?

### Answers

1. For small batches, interactive tasks, or early prototypes where predictability and low resource use matter more than throughput.
2. It maintains a job queue and assigns work to available workers in a pool.
3. Each worker loads engine/language resources and consumes memory/CPU; an unbounded pool can overwhelm the device.
4. It waits for every job and records each success/failure instead of stopping at the first rejection.

## Challenge: compare sequential and pooled batches

Use the same set of at least ten images. Measure total time with one worker and with a pool of two. Record memory/CPU symptoms and verify text quality is comparable. Choose the smaller pool if the speed gain is not worth resource cost.

### Example answer

```text
10 images, desktop: one worker 22 s; two workers 14 s
Memory: 1 worker stable; 2 workers used roughly 1.7x peak memory
Text quality: same on the tested samples
Decision: use two workers for desktop batch mode; cap browser/mobile at one worker
```

These numbers are illustrative. Run your own measurements on the devices and images you support.

## Key takeaways

- Schedulers queue jobs and dispatch them to a fixed worker pool.
- Use bounded concurrency and wait for jobs to settle before terminating the scheduler.
- Measure throughput, latency, memory, and UI responsiveness together.
- Add backpressure when the queue grows beyond the system's capacity.

## References

- [Tesseract.js API: scheduler methods](https://github.com/naptha/tesseract.js/blob/master/docs/api.md)
- [Workers vs. schedulers](https://github.com/naptha/tesseract.js/blob/master/docs/workers_vs_schedulers.md)
