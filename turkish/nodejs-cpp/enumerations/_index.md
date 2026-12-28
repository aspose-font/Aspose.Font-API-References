---
title: "Sınıflandırmalar"
second_title: "Aspose.Font için Node.js aracılığıyla C++"
description: "Yazı tipini TrueType formatlarına dönüştürmek için işlevler."
type: docs
url: /tr/nodejs-cpp/enumerations/
---

## Sınıflandırmalar

| Sınıflandırma | Açıklama |
| ----------- | ----------- |
| [FontSavingFormats](./fontsavingformats/) | Yazı tipi türünü belirtir. |
| [FontType](./fonttype/) | Yazı tipi türünü belirtir. |
| [TtfNameTableNameId](./ttfnametablenameid/) | NameId'yi belirtir. |
| [TtfNameTablePlatformId](./ttfnametableplatformid/) | PlatformId sınıflandırmasını temsil eder. |
| [TtfNameTableMSPlatformSpecificId](./ttfnametableMSPlatformSpecificId/) | MSPlatformSpecificId numaralandırmasını temsil eder. |
| [TtfNameTableMacPlatformSpecificId](./ttfnametableMacPlatformSpecificId/) | MacPlatformSpecificId numaralandırmasını temsil eder. |
| [TtfNameTableUnicodePlatformSpecificId](./ttfnametableUnicodePlatformSpecificId/) | UnicodePlatformSpecificId numaralandırmasını temsil eder. |
| [TtfNameTableMacLanguageId](./ttfnametablemaclanguageid/) | Macintosh platform dil kimliği numaralandırması. |
| [TtfNameTableMSLanguageId](./ttfnametablemslanguageid/) | Microsoft platform dil kimliği numaralandırması. |

### Example of using enumarations
```js
const AsposeFont = require('asposefontnodejs');

const font_file = "./fonts/Lora-Regular.ttf";

console.log("Aspose.Font for Node.js via C++ examples.");

AsposeFont().then(AsposeFontModule => {

    //define parameters for AsposeFontSetInfo
    const nameId = AsposeFontModule.TtfNameTableNameId.Description;
    const platformId = AsposeFontModule.TtfNameTablePlatformId.Microsoft;
    const platformSpecificId = AsposeFontModule.TtfNameTableMSPlatformSpecificId.Unicode_BMP_UCS2.value;
    const langID = Module.TtfNameTableMSLanguageId.English_United_States.value;
    const text = "Updated description";
    
    const json = AsposeFontSetInfo(font_file, nameId, platformId, platformSpecificId, langID, text);
    console.log("AsposeFontSetInfo => %O",  json.errorCode == 0 ? json.fileNameResult : json.errorText);
```