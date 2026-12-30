---
title: "AsposeFontGetScaledMetrics"
second_title: Aspose.Font for JavaScript via C++
description: "Get vertical font metrics at a specified font size."
type: docs
url: /javascript-cpp/glyph/asposefontgetscaledmetrics/
---

## AsposeFontGetScaledMetrics function

_Get vertical font metrics at a specified font size._

```js
function AsposeFontGetScaledMetrics(
    fileBlob,
    fileName,
    fontSize
)
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| fileBlob | ArrayBuffer or Uint8Array | Source TTF data. Pass `undefined` to reuse a file already loaded in the same module. |
| fileName | string | Name of the TTF file in the virtual file system. |
| fontSize | number | A positive, finite font size. |

Each value equals the corresponding font metric multiplied by `fontSize / unitsPerEM`. For the original horizontal header values, see [AsposeFontGetMetrics](../asposefontgetmetrics/).

### Return Value

The function returns a JSON object. Check `errorCode` before reading `metrics`.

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
    console.log(json.metrics);
};

input.onchange = async () => {
    const file = input.files[0];
    if (!file) return;
    const buffer = await file.arrayBuffer();
    worker.postMessage({
        operation: "AsposeFontGetScaledMetrics",
        params: [buffer, file.name, 24]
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
    const json = AsposeFontGetScaledMetrics(
        buffer, file.name, 24
    );
    if (json.errorCode !== 0) {
        console.error(json.errorText);
        return;
    }
    console.log(json.metrics);
};
```
