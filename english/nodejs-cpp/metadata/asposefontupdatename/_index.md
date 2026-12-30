---
title: "AsposeFontUpdateName"
second_title: Aspose.Font for Node.js via C++
description: "Update matching TrueType name records for a specific platform, encoding, and language."
type: docs
url: /nodejs-cpp/metadata/asposefontupdatename/
---

## AsposeFontUpdateName function

_Update matching TrueType name records for a specific platform, encoding, and language._

```js
AsposeFontModule.AsposeFontUpdateName(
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
| fileName | string | Path to a local TTF file. Relative paths start in the current working directory. |
| platformId | [TtfNameTablePlatformId](../../enumerations/ttfnametableplatformid/) | Platform of the name record. |
| platformSpecificId | number | Encoding ID for the platform, an integer from 0 to 65535. Microsoft Unicode BMP uses `1`. |
| nameId | [TtfNameTableNameId](../../enumerations/ttfnametablenameid/) | Name category, for example `FullName` or `FontFamily`. |
| languageId | number | Language ID from 0 to 65535. Microsoft US English uses `1033`. |
| text | string | Replacement text for the matching name records. |

The function updates existing records only. Use [AsposeFontSetInfo](../asposefontsetinfo/) to add a record. The examples update the US English full name for the Microsoft Unicode BMP encoding.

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
    const result = AsposeFontModule.AsposeFontUpdateName(
        fileName, AsposeFontModule.TtfNameTablePlatformId.Microsoft, 1,
        AsposeFontModule.TtfNameTableNameId.FullName, 1033, "Example Regular"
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
const result = AsposeFontModule.AsposeFontUpdateName(
    fileName, AsposeFontModule.TtfNameTablePlatformId.Microsoft, 1,
    AsposeFontModule.TtfNameTableNameId.FullName, 1033, "Example Regular"
);
if (result.errorCode !== 0) throw new Error(result.errorText);
console.log(result.fileNameResult);
```
