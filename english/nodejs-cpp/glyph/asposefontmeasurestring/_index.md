---
title: "AsposeFontMeasureString"
second_title: Aspose.Font for Node.js via C++
description: "Measure the width of a Unicode string at a specified font size."
type: docs
url: /nodejs-cpp/glyph/asposefontmeasurestring/
---

## AsposeFontMeasureString function

_Measure the width of a Unicode string at a specified font size._

```js
AsposeFontModule.AsposeFontMeasureString(
    fileName,
    text,
    fontSize
)
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| fileName | string | Path to a local TTF file. Relative paths start in the current working directory. |
| text | string | Unicode text to measure. |
| fontSize | number | A positive, finite font size. |

Use this function to check whether a line of text fits a given width. To measure a single glyph in font units, use [AsposeFontGetGlyphWidth](../asposefontgetglyphwidth/).

### Return Value

The function returns a JavaScript object. Check `errorCode` before using `width`.

| Field | Description |
| ----- | ----------- |
| errorCode | `0` on success or `1` on failure. |
| errorText | An empty string on success or an error message on failure. |
| width | The measured string width in the same units as `fontSize`. |

### Examples

Run either example with the `asposefontnodejs` package installed. Pass the font path as the first argument, for example `node example.cjs ./fonts/Lora-Regular.TTF`.

**CommonJS (example.cjs)**

```js
const AsposeFont = require("asposefontnodejs");

AsposeFont().then(AsposeFontModule => {
    const fileName = process.argv[2] || "./fonts/Lora-Regular.TTF";
    const result = AsposeFontModule.AsposeFontMeasureString(
        fileName, "AVenue", 24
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
const result = AsposeFontModule.AsposeFontMeasureString(
    fileName, "AVenue", 24
);
if (result.errorCode !== 0) throw new Error(result.errorText);
console.log(result.width);
```
