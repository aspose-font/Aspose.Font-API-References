---
title: "Énumérations"
second_title: "Aspose.Font pour Node.js via C++"
description: "Fonctions pour convertir les polices vers des formats TrueType."
type: docs
url: /fr/nodejs-cpp/enumerations/
---

## Énumérations

| Énumération | Description |
| ----------- | ----------- |
| [FontSavingFormats](./fontsavingformats/) | Spécifie le type de police. |
| [FontType](./fonttype/) | Spécifie le type de police. |
| [TtfNameTableNameId](./ttfnametablenameid/) | Spécifie le NameId. |
| [TtfNameTablePlatformId](./ttfnametableplatformid/) | Représente l'énumération PlatformId. |
| [TtfNameTableMSPlatformSpecificId](./ttfnametableMSPlatformSpecificId/) | Représente l'énumération MSPlatformSpecificId. |
| [TtfNameTableMacPlatformSpecificId](./ttfnametableMacPlatformSpecificId/) | Représente l'énumération MacPlatformSpecificId. |
| [TtfNameTableUnicodePlatformSpecificId](./ttfnametableUnicodePlatformSpecificId/) | Représente l'énumération UnicodePlatformSpecificId. |
| [TtfNameTableMacLanguageId](./ttfnametablemaclanguageid/) | Énumération des identifiants de langue de la plateforme Macintosh. |
| [TtfNameTableMSLanguageId](./ttfnametablemslanguageid/) | Énumération des identifiants de langue de la plateforme Microsoft. |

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