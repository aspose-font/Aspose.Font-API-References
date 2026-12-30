---
title: "AsposeFontGetScaledMetrics"
second_title: Aspose.Font for Node.js via C++
description: "Get vertical font metrics at a specified font size."
type: docs
url: /nodejs-cpp/glyph/asposefontgetscaledmetrics/
---

## AsposeFontGetScaledMetrics function

_Get vertical font metrics at a specified font size._

```js
AsposeFontModule.AsposeFontGetScaledMetrics(
    fileName,
    fontSize
)
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| fileName | string | Path to a local TTF file. Relative paths start in the current working directory. |
| fontSize | number | A positive, finite font size. |

Each value equals the corresponding font metric multiplied by `fontSize / unitsPerEM`. For the original horizontal header values, see [AsposeFontGetMetrics](../asposefontgetmetrics/).

### Return Value

The function returns a JavaScript object. Check `errorCode` before using `metrics`.

| Field | Description |
| ----- | ----------- |
| errorCode | `0` on success or `1` on failure. |
| errorText | An empty string on success or an error message on failure. |
| metrics | An object containing the five scaled measurements listed below. |

| Property | Description |
| -------- | ----------- |
| ascender | Height above the baseline. |
| descender | Signed distance to the descent line, typically negative. |
| typoAscender | Typographic ascender from the OS/2 table. |
| typoDescender | Typographic descender from the OS/2 table. |
| typoLineGap | Additional spacing between lines from the OS/2 table. |

If the OS/2 table is missing, the typographic values fall back to the corresponding horizontal header metrics.

### Examples

Run either example with the `asposefontnodejs` package installed. Pass the font path as the first argument, for example `node example.cjs ./fonts/Lora-Regular.TTF`.

**CommonJS (example.cjs)**

```js
const AsposeFont = require("asposefontnodejs");

AsposeFont().then(AsposeFontModule => {
    const fileName = process.argv[2] || "./fonts/Lora-Regular.TTF";
    const result = AsposeFontModule.AsposeFontGetScaledMetrics(
        fileName, 24
    );
    if (result.errorCode !== 0) throw new Error(result.errorText);
    console.log(result.metrics);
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
const result = AsposeFontModule.AsposeFontGetScaledMetrics(
    fileName, 24
);
if (result.errorCode !== 0) throw new Error(result.errorText);
console.log(result.metrics);
```
