---
title: "AsposeFontGetGlyphWidth"
second_title: Aspose.Font for Node.js via C++
description: "Get the horizontal advance of a glyph in font units."
type: docs
url: /nodejs-cpp/glyph/asposefontgetglyphwidth/
---

## AsposeFontGetGlyphWidth function

_Get the horizontal advance of a glyph in font units._

```js
AsposeFontModule.AsposeFontGetGlyphWidth(
    fileName,
    codePoint
)
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| fileName | string | Path to a local TTF file. Relative paths start in the current working directory. |
| codePoint | number | Unicode scalar value of the character, for example `"A".codePointAt(0)` returns `65`. |

The advance controls where the next glyph starts. The visible outline can extend beyond this distance. See [AsposeFontGetGlyphBBox](../asposefontgetglyphbbox/) for the bounding box.

Use Unicode scalar values from `0` to `0x10FFFF`, excluding surrogates (`0xD800` through `0xDFFF`). If a character maps to glyph ID `0` (`.notdef`) or has no glyph, the function returns an error.

### Return Value

The function returns a JavaScript object. Check `errorCode` before using `width`.

| Field | Description |
| ----- | ----------- |
| errorCode | `0` on success or `1` on failure. |
| errorText | An empty string on success or an error message on failure. |
| width | The horizontal advance in unscaled font units. |

### Examples

Run either example with the `asposefontnodejs` package installed. Pass the font path as the first argument, for example `node example.cjs ./fonts/Lora-Regular.TTF`.

**CommonJS (example.cjs)**

```js
const AsposeFont = require("asposefontnodejs");

AsposeFont().then(AsposeFontModule => {
    const fileName = process.argv[2] || "./fonts/Lora-Regular.TTF";
    const result = AsposeFontModule.AsposeFontGetGlyphWidth(
        fileName, "A".codePointAt(0)
    );
    if (result.errorCode !== 0) throw new Error(result.errorText);
    console.log(result.width);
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
const result = AsposeFontModule.AsposeFontGetGlyphWidth(
    fileName, "A".codePointAt(0)
);
if (result.errorCode !== 0) throw new Error(result.errorText);
console.log(result.width);
```
