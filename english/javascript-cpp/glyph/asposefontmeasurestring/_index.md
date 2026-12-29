---
title: "AsposeFontMeasureString"
second_title: Aspose.Font for JavaScript via C++
description: "Measure the width of a Unicode string at a specified font size."
type: docs
url: /javascript-cpp/glyph/asposefontmeasurestring/
---

## AsposeFontMeasureString function

_Measure the width of a Unicode string at a specified font size._

```js
function AsposeFontMeasureString(
    fileBlob,
    fileName,
    text,
    fontSize
)
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| fileBlob | ArrayBuffer or Uint8Array | Source TTF data. Pass `undefined` to reuse a file already loaded in the same module. |
| fileName | string | Name of the TTF file in the virtual file system. |
| text | string | Unicode text to measure. |
| fontSize | number | A positive, finite font size. |

Use this function to check whether a line of text fits a given width. To measure a single glyph in font units, use [AsposeFontGetGlyphWidth](../asposefontgetglyphwidth/).

### Return Value

The function returns a JSON object. Check `errorCode` before reading `width`.

| Field | Description |
| ----- | ----------- |
| errorCode | `0` on success or `1` on failure. |
| errorText | An empty string on success or an error message on failure. |
| width | The measured string width in the same units as `fontSize`. |

### Examples

Use either example with a file input such as `<input type="file" id="font" accept=".ttf" disabled>`.

**Web Worker example**

```js
const input = document.getElementById("font");
const worker = new Worker("AsposeFontforJS.js");
worker.onerror = event => console.error(event.message);
worker.onmessage = event => {
    if (event.data === "ready") {
        input.disabled = false;
        return;
    }
    const { json } = event.data;
    if (json.errorCode !== 0) {
        console.error(json.errorText);
        return;
    }
    console.log(json.width);
};

input.onchange = async () => {
    const file = input.files[0];
    if (!file) return;
    const buffer = await file.arrayBuffer();
    worker.postMessage({
        operation: "AsposeFontMeasureString",
        params: [buffer, file.name, "AVenue", 24]
    }, [buffer]);
};
```

**Simple example**

Run this code after `AsposeFontforJS.js` has initialized.

```js
const input = document.getElementById("font");
input.disabled = false;
input.onchange = async () => {
    const file = input.files[0];
    if (!file) return;
    const buffer = await file.arrayBuffer();
    const json = AsposeFontMeasureString(
        buffer, file.name, "AVenue", 24
    );
    if (json.errorCode !== 0) {
        console.error(json.errorText);
        return;
    }
    console.log(json.width);
};
```
