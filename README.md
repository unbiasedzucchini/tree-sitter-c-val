Tree-sitter C assets for Val Town
=================================

This repo hosts prebuilt WebAssembly artifacts for running Tree-sitter C parsing in serverless runtimes (e.g. Val Town).

- `web-tree-sitter.js` and `web-tree-sitter.wasm` were built from tree-sitter commit `eacb95c85da15005f091729f3225609d0db67963` (`serverless` branch) using `cargo xtask build-wasm` followed by `npm run build:ts` in `lib/binding_web`.
- `tree-sitter-c.wasm` was built from tree-sitter-c commit `ae19b676b13bdcc13b7665397e6d9b14975473dd` (`serverless` branch) via `tree-sitter build --wasm`.

Raw URLs (for direct loading):

- `https://raw.githubusercontent.com/unbiasedzucchini/tree-sitter-c-val/main/web-tree-sitter.js`
- `https://raw.githubusercontent.com/unbiasedzucchini/tree-sitter-c-val/main/web-tree-sitter.wasm`
- `https://raw.githubusercontent.com/unbiasedzucchini/tree-sitter-c-val/main/tree-sitter-c.wasm`

Example (Deno / Val Town):

```ts
import { Parser, Language } from "https://raw.githubusercontent.com/unbiasedzucchini/tree-sitter-c-val/main/web-tree-sitter.js";

await Parser.init({
  locateFile: (path) => new URL(path, "https://raw.githubusercontent.com/unbiasedzucchini/tree-sitter-c-val/main/").toString(),
});
const C = await Language.load("https://raw.githubusercontent.com/unbiasedzucchini/tree-sitter-c-val/main/tree-sitter-c.wasm");
const parser = new Parser();
parser.setLanguage(C);
console.log(parser.parse("int main() {}").rootNode.toString());
```

License
-------

MIT (see `LICENSE`). Upstream tree-sitter and tree-sitter-c are MIT licensed.
