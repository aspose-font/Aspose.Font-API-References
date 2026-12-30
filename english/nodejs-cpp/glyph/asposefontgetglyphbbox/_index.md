---
title: "AsposeFontGetGlyphBBox"
second_title: Aspose.Font for Node.js via C++
description: "Get the bounding box reported for a glyph in a TrueType font."
type: docs
url: /nodejs-cpp/glyph/asposefontgetglyphbbox/
---

## AsposeFontGetGlyphBBox function

_Get the bounding box reported for a glyph in a TrueType font._

```js
AsposeFontModule.AsposeFontGetGlyphBBox(
    fileName,
    codePoint
)
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| fileName | string | Path to a local TTF file. Relative paths start in the current working directory. |
| codePoint | number | Unicode scalar value of the character, for example `"A".codePointAt(0)` returns `65`. |

If the font has no bounding box for the glyph, the library returns the bounding box of the entire font. For the outline itself, use [AsposeFontGetGlyphPath](../asposefontgetglyphpath/).

Use Unicode scalar values from `0` to `0x10FFFF`, excluding surrogates (`0xD800` through `0xDFFF`). If a character maps to glyph ID `0` (`.notdef`) or has no glyph, the function returns an error.

### Return Value

The function returns a JavaScript object. Check `errorCode` before using `bbox`.

| Field | Description |
| ----- | ----------- |
| errorCode | `0` on success or `1` on failure. |
| errorText | An empty string on success or an error message on failure. |
| bbox | An object with numeric `xMin`, `yMin`, `xMax`, and `yMax` coordinates in font units. |

Calculate the box width with `bbox.xMax - bbox.xMin` and its height with `bbox.yMax - bbox.yMin`.

### Examples

Run either example with the `asposefontnodejs` package installed. Pass the font path as the first argument, for example `node example.cjs ./fonts/Lora-Regular.TTF`.

**CommonJS (example.cjs)**

```js
const AsposeFont = require("asposefontnodejs");

AsposeFont().then(AsposeFontModule => {
    const fileName = process.argv[2] || "./fonts/Lora-Regular.TTF";
    const result = AsposeFontModule.AsposeFontGetGlyphBBox(
        fileName, "A".codePointAt(0)
    );
    if (result.errorCode !== 0) throw new Error(result.errorText);
    console.log(result.bbox);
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
const result = AsposeFontModule.AsposeFontGetGlyphBBox(
    fileName, "A".codePointAt(0)
);
if (result.errorCode !== 0) throw new Error(result.errorText);
console.log(result.bbox);
```
