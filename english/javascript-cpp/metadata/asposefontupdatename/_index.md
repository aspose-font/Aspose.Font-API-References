---
title: "AsposeFontUpdateName"
second_title: Aspose.Font for JavaScript via C++
description: "Update matching TrueType name records for a specific platform, encoding, and language."
type: docs
url: /javascript-cpp/metadata/asposefontupdatename/
---

## AsposeFontUpdateName function

_Update matching TrueType name records for a specific platform, encoding, and language._

```js
function AsposeFontUpdateName(
    fileBlob,
    fileName,
    platformId,
    platformSpecificId,
    nameId,
    languageId,
    text
)
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| fileBlob | ArrayBuffer or Uint8Array | Source TTF data. Pass `undefined` to reuse a file already loaded in the same module. |
| fileName | string | Name of the TTF file in the virtual file system. |
| platformId | [TtfNameTablePlatformId](../../enumerations/ttfnametableplatformid/) | Platform of the name record. |
| platformSpecificId | number | Encoding ID for the platform, an integer from 0 to 65535. Microsoft Unicode BMP uses `1`. |
| nameId | [TtfNameTableNameId](../../enumerations/ttfnametablenameid/) | Name category, for example `FullName` or `FontFamily`. |
| languageId | number | Language ID from 0 to 65535. Microsoft US English uses `1033`. |
| text | string | Replacement text for the matching name records. |

The function updates existing records only. Use [AsposeFontSetInfo](../asposefontsetinfo/) to add a record. The examples update the US English full name for the Microsoft Unicode BMP encoding.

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
        operation: "AsposeFontUpdateName",
        params: [buffer, file.name, "Module.TtfNameTablePlatformId.Microsoft", 1, "Module.TtfNameTableNameId.FullName", 1033, "Example Regular"]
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
    const json = AsposeFontUpdateName(
        buffer, file.name, Module.TtfNameTablePlatformId.Microsoft, 1, Module.TtfNameTableNameId.FullName, 1033, "Example Regular"
    );
    if (json.errorCode !== 0) {
        console.error(json.errorText);
        return;
    }
    const bytes = Module.FS.readFile(json.fileNameResult);
    console.log(json.fileNameResult, bytes);
};
```
