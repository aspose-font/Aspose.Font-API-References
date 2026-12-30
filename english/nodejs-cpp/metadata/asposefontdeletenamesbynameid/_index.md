---
title: "AsposeFontDeleteNamesByNameId"
second_title: Aspose.Font for Node.js via C++
description: "Delete every TrueType name record with the specified name ID."
type: docs
url: /nodejs-cpp/metadata/asposefontdeletenamesbynameid/
---

## AsposeFontDeleteNamesByNameId function

_Delete every TrueType name record with the specified name ID._

```js
AsposeFontModule.AsposeFontDeleteNamesByNameId(
    fileName,
    nameId
)
```

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| fileName | string | Path to a local TTF file. Relative paths start in the current working directory. |
| nameId | [TtfNameTableNameId](../../enumerations/ttfnametablenameid/) | Name category, for example `FullName` or `FontFamily`. |

The examples remove the full name across all platforms, encodings, and languages. To remove only one matching entry, use [AsposeFontDeleteName](../asposefontdeletename/).

The original file stays unchanged. Use [AsposeFontGetInfo](../asposefontgetinfo/) to inspect the records before editing. The process needs write access to the directory containing the font.

### Return Value

The function returns a JavaScript object. Check `errorCode` before using `fileNameResult`.

| Field | Description |
| ----- | ----------- |
| errorCode | `0` on success or `1` on failure. |
| errorText | An empty string on success or an error message on failure. |
| fileNameResult | Path to the edited TTF file. For `sample.ttf`, the first copy is `sample.ttf.edited.ttf`. If that path exists, the function adds a numeric suffix such as `.edited-1.ttf`. |

### Examples

Run either example with the `asposefontnodejs` package installed. Pass the font path as the first argument, for example `node example.cjs ./fonts/Lora-Regular.TTF`.

**CommonJS (example.cjs)**

```js
const AsposeFont = require("asposefontnodejs");

AsposeFont().then(AsposeFontModule => {
    const fileName = process.argv[2] || "./fonts/Lora-Regular.TTF";
    const result = AsposeFontModule.AsposeFontDeleteNamesByNameId(
        fileName, AsposeFontModule.TtfNameTableNameId.FullName
    );
    if (result.errorCode !== 0) throw new Error(result.errorText);
    console.log(result.fileNameResult);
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
const result = AsposeFontModule.AsposeFontDeleteNamesByNameId(
    fileName, AsposeFontModule.TtfNameTableNameId.FullName
);
if (result.errorCode !== 0) throw new Error(result.errorText);
console.log(result.fileNameResult);
```
