# One confirmation dialog, three implementations

The companion examples for **Adding mouse support to a Ratatui dialog without breaking keyboard shortcuts**. You renamed a note from “Trip notes” to “Summer in Stockholm”. The question is **Discard unsaved changes?** Click **Yes** or press `y` to restore the saved title. Click **No** or press `n` to keep your edit. No has focus initially, so Enter keeps the edit too. Esc dismisses the question without discarding.

| Stage | What the application implements | Run locally |
| --- | --- | --- |
| 1. Manual | [Ratatui layout](src/layout.rs), [focus, hit testing and activation](src/manual.rs) | `cargo run --locked -- manual` |
| 2. Buttons | Same layout, [two ratcn buttons](src/buttons.rs) | `cargo run --locked -- buttons` |
| 3. Dialog | [A Nord-themed ratcn dialog](src/dialog.rs); drag its border, then click either action | `cargo run --locked -- dialog` |

Press Ctrl+C to exit. All three use the [same state and shortcuts](src/main.rs) and the [ratcn docs demo host](https://github.com/kristoferlund/ratcn/tree/e705c68b64cede5aa2425d6d0694336f1fc51400/demos/shared) for a terminal or browser. Stage 1 uses the host’s normalized events, but no ratcn controls or event routing.

## Browser build

Install [Trunk](https://trunkrs.dev/) and the Rust target `wasm32-unknown-unknown`. Run `trunk serve` and open `/?stage=manual`, `/?stage=buttons` or `/?stage=dialog`.

To build the static bundle used by the blog:

```sh
trunk build --release --locked --public-url ./
```

`dist/` includes the WebAssembly, its loader, and the same Rust files the article excerpts. Copy the contents to the blog’s `public/demos/confirm/` and pin the corresponding commit in the blog’s snippet component when updating the examples.
