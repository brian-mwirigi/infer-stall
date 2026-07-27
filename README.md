# InferStall

**Find where the CPU stalls the GPU in inference engines.**

When continuous batching under-utilizes silicon, the villain is often synchronous Python / asyncio between the OpenAI API server and the CUDA dispatch queue.

## Job-to-be-done
Correlate scheduler timeline events with GPU idle gaps — actionable line-level blame, not another raw nsys dump.

## Status
Planned — BIP-100 friction #5. (Crowded space; ship only if we beat nsys UX for this specific job.)

## Author
[Brian Munene Mwirigi](https://brianmunene.me)

MIT
