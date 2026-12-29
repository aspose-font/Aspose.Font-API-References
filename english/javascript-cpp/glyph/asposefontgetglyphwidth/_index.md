---
title: "AsposeFontGetGlyphWidth"
second_title: Aspose.Font for JavaScript via C++
description: "Get the horizontal advance of a glyph in font units."
type: docs
url: /javascript-cpp/glyph/asposefontgetglyphwidth/
---

## AsposeFontGetGlyphWidth function

_Get the horizontal advance of a glyph in font units._

```js
function AsposeFontGetGlyphWidth(
    fileBlob,
    fileName,
    codePoint
)
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| fileBlob | ArrayBuffer or Uint8Array | Source TTF data. Pass `undefined` to reuse a file already loaded in the same module. |
| fileName | string | Name of the TTF file in the virtual file system. |
| codePoint | number | Unicode scalar value of the character, for example `"A".codePointAt(0)` returns `65`. |

The advance controls where the next glyph starts. The visible outline can extend beyond this distance. See [AsposeFontGetGlyphBBox](../asposefontgetglyphbbox/) for the bounding box.

Use Unicode scalar values from `0` to `0x10FFFF`, excluding surrogates (`0xD800` through `0xDFFF`). If a character maps to glyph ID `0` (`.notdef`) or has no glyph, the function returns an error.

### Return Value

The function returns a JSON object. Check `errorCode` before reading `width`.

| Field | Description |
| ----- | ----------- |
| errorCode | `0` on success or `1` on failure. |
| errorText | An empty string on success or an error message on failure. |
| width | The horizontal advance in unscaled font units. |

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
        operation: "AsposeFontGetGlyphWidth",
        params: [buffer, file.name, "A".codePointAt(0)]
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
    const json = AsposeFontGetGlyphWidth(
        buffer, file.name, "A".codePointAt(0)
    );
    if (json.errorCode !== 0) {
        console.error(json.errorText);
        return;
    }
    console.log(json.width);
};
```
