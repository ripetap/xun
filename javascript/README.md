# @ripetap/xun

Parser and encoder for [XUN](https://github.com/ripetap/xun) (X Unquoted Notation).

```bash
npm install @ripetap/xun
```

```js
import { readFileSync, writeFileSync } from "node:fs";
import { parse, encode } from "@ripetap/xun";

// Parse
const doc = parse(readFileSync("config.xun", "utf8"));

// Encode
const text = encode(doc);
writeFileSync("output.xun", text, "utf8");
```
