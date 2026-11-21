# Blyx Kestrel

Run a bounded number of simulation ticks per rendered frame, carry fractional frame time and interpolate a moving object between updates.

This extension includes the Blyx Kestrel 0.1.0 source, a runnable example and completions for its public functions. It uses the Blyx Language extension for syntax highlighting and execution.

## Run in the editor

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

## Use Kestrel in a project

Extract the starter into a new folder. It contains `main.blyx`, the licensed framework source in `vendor/kestrel`, and a VS Code task. With the Blyx 0.2.1 compiler and host toolchain installed, run `blyxc native-run main.blyx` from that folder. Type `blyx-kestrel-` in a Blyx file to see the framework completions. [Download the starter ZIP](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-kestrel-starter-0.1.0.zip)

[API and input requirements](https://www.blyx-lang.space/packages/kestrel) · [Framework source](https://github.com/Rahulchaube1/blyx-kestrel/tree/10469a81c17a5cf4f0b9d02cc1dcd071e1e45648) · [Report an issue](https://github.com/Rahulchaube1/blyx-kestrel/issues)

[GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) · [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube)
