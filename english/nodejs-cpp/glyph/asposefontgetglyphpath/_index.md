---
title: "AsposeFontGetGlyphPath"
second_title: Aspose.Font for Node.js via C++
description: "Read the outline of a glyph as a sequence of drawing commands."
type: docs
url: /nodejs-cpp/glyph/asposefontgetglyphpath/
---

## AsposeFontGetGlyphPath function

_Read the outline of a glyph as a sequence of drawing commands._

```js
AsposeFontModule.AsposeFontGetGlyphPath(
    fileName,
    codePoint
)
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| fileName | string | Path to a local TTF file. Relative paths start in the current working directory. |
| codePoint | number | Unicode scalar value of the character, for example `"A".codePointAt(0)` returns `65`. |

Each command is an array. The first element identifies the operation and the remaining elements contain its coordinates.

Use Unicode scalar values from `0` to `0x10FFFF`, excluding surrogates (`0xD800` through `0xDFFF`). If a character maps to glyph ID `0` (`.notdef`) or has no glyph, the function returns an error.

### Return Value

The function returns a JavaScript object. Check `errorCode` before using `path`.

| Field | Description |
| ----- | ----------- |
| errorCode | `0` on success or `1` on failure. |
| errorText | An empty string on success or an error message on failure. |
| path | An ordered array of commands in font coordinates. A glyph with an empty outline returns `[]`. |

| Command | Meaning |
| ------- | ------- |
| `["M", x, y]` | Start a contour at the specified point. |
| `["L", x, y]` | Draw a straight line to the point. |
| `["C", x1, y1, x2, y2, x3, y3]` | Draw a cubic Bezier curve using two control points and the endpoint `(x3, y3)`. |
| `["Z"]` | Close the current contour. |

### Examples

Run either example with the `asposefontnodejs` package installed. Pass the font path as the first argument, for example `node example.cjs ./fonts/Lora-Regular.TTF`.

**CommonJS (example.cjs)**

```js
const AsposeFont = require("asposefontnodejs");

AsposeFont().then(AsposeFontModule => {
    const fileName = process.argv[2] || "./fonts/Lora-Regular.TTF";
    const result = AsposeFontModule.AsposeFontGetGlyphPath(
        fileName, "A".codePointAt(0)
    );
    if (result.errorCode !== 0) throw new Error(result.errorText);
    console.log(result.path);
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
const result = AsposeFontModule.AsposeFontGetGlyphPath(
    fileName, "A".codePointAt(0)
);
if (result.errorCode !== 0) throw new Error(result.errorText);
console.log(result.path);
```
