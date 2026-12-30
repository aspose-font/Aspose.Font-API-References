---
title: "AsposeFontGetKerning"
second_title: Aspose.Font for JavaScript via C++
description: "Get the kerning adjustment for an ordered pair of characters."
type: docs
url: /javascript-cpp/glyph/asposefontgetkerning/
---

## AsposeFontGetKerning function

_Get the kerning adjustment for an ordered pair of characters._

```js
function AsposeFontGetKerning(
    fileBlob,
    fileName,
    left,
    right
)
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| fileBlob | ArrayBuffer or Uint8Array | Source TTF data. Pass `undefined` to reuse a file already loaded in the same module. |
| fileName | string | Name of the TTF file in the virtual file system. |
| left | number | Unicode code point of the first character. |
| right | number | Unicode code point of the second character. |

A value of `0` means the library returned no adjustment for the pair. Reversing the two characters can change the result.

Use Unicode scalar values from `0` to `0x10FFFF`, excluding surrogates (`0xD800` through `0xDFFF`). If a character maps to glyph ID `0` (`.notdef`) or has no glyph, the function returns an error.

### Return Value

The function returns a JSON object. Check `errorCode` before reading `kerning`.

| Field | Description |
| ----- | ----------- |
| errorCode | `0` on success or `1` on failure. |
| errorText | An empty string on success or an error message on failure. |
| kerning | The signed spacing adjustment in font units. A negative value brings the glyphs closer together. |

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
    console.log(json.kerning);
};

input.onchange = async () => {
    const file = input.files[0];
    if (!file) return;
    const buffer = await file.arrayBuffer();
    worker.postMessage({
        operation: "AsposeFontGetKerning",
        params: [buffer, file.name, "A".codePointAt(0), "V".codePointAt(0)]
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
    const json = AsposeFontGetKerning(
        buffer, file.name, "A".codePointAt(0), "V".codePointAt(0)
    );
    if (json.errorCode !== 0) {
        console.error(json.errorText);
        return;
    }
    console.log(json.kerning);
};
```
