---
title: "AsposeFontGetKerning"
second_title: Aspose.Font for Node.js via C++
description: "Get the kerning adjustment for an ordered pair of characters."
type: docs
url: /nodejs-cpp/glyph/asposefontgetkerning/
---

## AsposeFontGetKerning function

_Get the kerning adjustment for an ordered pair of characters._

```js
AsposeFontModule.AsposeFontGetKerning(
    fileName,
    left,
    right
)
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| fileName | string | Path to a local TTF file. Relative paths start in the current working directory. |
| left | number | Unicode code point of the first character. |
| right | number | Unicode code point of the second character. |

A value of `0` means the library returned no adjustment for the pair. Reversing the two characters can change the result.

Use Unicode scalar values from `0` to `0x10FFFF`, excluding surrogates (`0xD800` through `0xDFFF`). If a character maps to glyph ID `0` (`.notdef`) or has no glyph, the function returns an error.

### Return Value

The function returns a JavaScript object. Check `errorCode` before using `kerning`.

| Field | Description |
| ----- | ----------- |
| errorCode | `0` on success or `1` on failure. |
| errorText | An empty string on success or an error message on failure. |
| kerning | The signed spacing adjustment in font units. A negative value brings the glyphs closer together. |

### Examples

Run either example with the `asposefontnodejs` package installed. Pass the font path as the first argument, for example `node example.cjs ./fonts/Lora-Regular.TTF`.

**CommonJS (example.cjs)**

```js
const AsposeFont = require("asposefontnodejs");

AsposeFont().then(AsposeFontModule => {
    const fileName = process.argv[2] || "./fonts/Lora-Regular.TTF";
    const result = AsposeFontModule.AsposeFontGetKerning(
        fileName, "A".codePointAt(0), "V".codePointAt(0)
    );
    if (result.errorCode !== 0) throw new Error(result.errorText);
    console.log(result.kerning);
}).catch(error => {
    console.error(error);
    process.exitCode = 1;
});
```

**ES modules (example.mjs)**

```js
import AsposeFont from "asposefontnodejs";

const AsposeFontModule = await AsposeFont();
const fileName = process.argv[2] || "./fonts/Lora-Regular.TTF";
const result = AsposeFontModule.AsposeFontGetKerning(
    fileName, "A".codePointAt(0), "V".codePointAt(0)
);
if (result.errorCode !== 0) throw new Error(result.errorText);
console.log(result.kerning);
```
