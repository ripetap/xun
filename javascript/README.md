# @xu-language/xun

Parser and encoder for [XUN](https://github.com/xu-language/xun) (X Unquoted Notation).

```bash
npm install @xu-language/xun
```

```js
import { readFileSync, writeFileSync } from "node:fs";
import { parse, encode } from "@xu-language/xun";

// Parse
const doc = parse(readFileSync("config.xun", "utf8"));

// Encode
const text = encode(doc);
writeFileSync("output.xun", text, "utf8");
```
