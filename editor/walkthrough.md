## Inspect a stalled game frame

Use whole milliseconds from 0 to 1,000,000,000, a positive step and a remainder smaller than that step. max_steps is 1–1,000,000. The clock returns an empty vector for invalid input. A frame cap discards whole ticks only. The simulation takes frame durations from the caller so a replay needs no wall clock.

1. Open an empty file named `kestrel-demo.blyx`.
2. Type `blyx-kestrel-demo` and select **Kestrel — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
3
5
20
0.5
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-kestrel)
