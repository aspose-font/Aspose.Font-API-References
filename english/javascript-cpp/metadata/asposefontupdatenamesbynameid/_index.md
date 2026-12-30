---
title: "AsposeFontUpdateNamesByNameId"
second_title: Aspose.Font for JavaScript via C++
description: "Replace the text of every TrueType name record with the specified name ID."
type: docs
url: /javascript-cpp/metadata/asposefontupdatenamesbynameid/
---

## AsposeFontUpdateNamesByNameId function

_Replace the text of every TrueType name record with the specified name ID._

```js
function AsposeFontUpdateNamesByNameId(
    fileBlob,
    fileName,
    nameId,
    text
)
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| fileBlob | ArrayBuffer or Uint8Array | Source TTF data. Pass `undefined` to reuse a file already loaded in the same module. |
| fileName | string | Name of the TTF file in the virtual file system. |
| nameId | [TtfNameTableNameId](../../enumerations/ttfnametablenameid/) | Name category, for example `FullName` or `FontFamily`. |
| text | string | Replacement text for the matching name records. |

The examples replace every localized full name with the same text. To change only one language, use [AsposeFontUpdateName](../asposefontupdatename/).

The original font stays unchanged. Use [AsposeFontGetInfo](../asposefontgetinfo/) to inspect its records before editing. In a Web Worker, pass enumeration members as strings so the worker can resolve them in its own module.

### Return Value

The function returns a JSON object. Check `errorCode` before reading `fileNameResult`.

| Field | Description |
| ----- | ----------- |
| errorCode | `0` on success or `1` on failure. |
| errorText | An empty string on success or an error message on failure. |
| fileNameResult | The path of the edited copy in the virtual file system. For `sample.ttf`, the first output is `sample.ttf.edited.ttf`. Later copies receive a numeric suffix. |

On success, the Web Worker also returns the edited font bytes in `event.data.params[0]`.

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
    const bytes = event.data.params[0];
    console.log(json.fileNameResult, bytes);
};

input.onchange = async () => {
    const file = input.files[0];
    if (!file) return;
    const buffer = await file.arrayBuffer();
    worker.postMessage({
        operation: "AsposeFontUpdateNamesByNameId",
        params: [buffer, file.name, "Module.TtfNameTableNameId.FullName", "Example Regular"]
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
    const json = AsposeFontUpdateNamesByNameId(
        buffer, file.name, Module.TtfNameTableNameId.FullName, "Example Regular"
    );
    if (json.errorCode !== 0) {
        console.error(json.errorText);
        return;
    }
    const bytes = Module.FS.readFile(json.fileNameResult);
    console.log(json.fileNameResult, bytes);
};
```
