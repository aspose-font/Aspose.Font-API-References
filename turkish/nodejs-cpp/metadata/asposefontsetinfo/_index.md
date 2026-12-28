---
title: "AsposeFontSetInfo"
second_title: "Aspose.Font için Node.js aracılığıyla C++"
description: "Bir Yazı Tipi dosyasına bilgi (metadata) ayarla."
type: docs
url: /tr/nodejs-cpp/metadata/asposefontsetinfo/
---
## AsposeFontSetInfo function

_Bir Font dosyasına bilgi (metadata) ayarla._

```js
function AsposeFontSetInfo(
    fileName,
    nameId, 
    platformId, 
    platformSpecificId, 
    languageId, 
    text
)
```

| Parametre | Tür | Açıklama |
| --------- | ---- | ----------- |
| fileName | string | Dosya adı. |
| nameId | TtfNameTableNameId | Ad tanımlayıcısı, mantıksal dize kategorisi, [`NameId`](../../enumerations/ttfnametablenameid/) sayımı tarafından belirtilir |
|  | platformId | TtfNameTablePlatformId | Platform tanımlayıcısı |
| platformSpecificId | int | Platforma özgü kodlama tanımlayıcısı. Lütfen, aşağıdaki sayımlardan birinin değerini kullanın - [`UnicodePlatformSpecificId`](../../enumerations/ttfnametableunicodeplatformspecificid/), [`MacPlatformSpecificId`](../../ttfnametable.macplatformspecificid/), [`MSPlatformSpecificId`](../../enumerations/ttfnametablemsplatformspecificid/). Hangi sayımın kullanılacağı bağlam tarafından tanımlanır (*platformId* parametresi). |
| languageId | int | Dil tanımlayıcısı. Lütfen, bağlama bağlı olarak [`MSLanguageId`](../../enumerations/ttfnametablemslanguageid/) veya [`MacLanguageId`](../../enumerations/ttfnametablemaclanguageid/) sayımlarının değerini kullanın, *platformId* parametresi tarafından tanımlanır. |
|  | metin | string | Gerçek dize verisi |

### Dönüş Değeri

JSON nesnesi
| Alan | Açıklama |
| ----- | ----------- |
|  | errorCode | kod hatası (0 hata yok) |
|  | errorText | metin hatası ("" hata yok) |
|  | fileNameResult | sonuç dosya adı |

### Örnekler

**Common js modules**:
```js
const AsposeFont = require('asposefontnodejs');

const font_file = "./fonts/Lora-Regular.ttf";

console.log("Aspose.Font for Node.js via C++ examples.");

AsposeFont().then(AsposeFontModule => {

    //AsposeSetInfo - set metadata info into font
    const nameId = AsposeFontModule.TtfNameTableNameId.Description;
    const platformId = AsposeFontModule.TtfNameTablePlatformId.Microsoft;
    const platformSpecificId = AsposeFontModule.TtfNameTableMSPlatformSpecificId.Unicode_BMP_UCS2.value;
    const langID = Module.TtfNameTableMSLanguageId.English_United_States.value;
    const text = "Updated description";
    
    const json = AsposeFontSetInfo(font_file, nameId, platformId, platformSpecificId, langID, text);
    console.log("AsposeFontSetInfo => %O",  json.errorCode == 0 ? json.fileNameResult : json.errorText);
});
```
**ECMAScript\ES6 js modules:**:
```js
import AsposeFont from 'asposefontnodejs';

const font_file ="./fonts/arial.ttf";

console.log('Aspose.Font for Node.js via C++ example');

const AsposeFontModule = await AsposeFont();

//AsposeSetInfo - set metadata info into font
const nameId = AsposeFontModule.TtfNameTableNameId.Description;
const platformId = AsposeFontModule.TtfNameTablePlatformId.Microsoft;
const platformSpecificId = AsposeFontModule.TtfNameTableMSPlatformSpecificId.Unicode_BMP_UCS2.value;
const langID = Module.TtfNameTableMSLanguageId.English_United_States.value;
const text = "Updated description";

const json = AsposeFontModule.AsposeFontSetInfo(font_file, nameId, platformId, platformSpecificId, langID, text);
console.log("AsposeFontSetInfo => %O",  json.errorCode == 0 ? json.fileNameResult : json.errorText);
```

### Ayrıca Bakınız

* enum [TtfNameTableNameId](../../enumerations/ttfnametablenameid/)
* enum [TtfNameTablePlatformId](../../enumerations/ttfnametableplatformid/)
* enum [TtfNameTableMacPlatformSpecificId](../../enumerations/ttfnametablemacplatformspecificid/)
* enum [TtfNameTableMSPlatformSpecificId](../../enumerations/ttfnametablemsplatformspecificid/)
* enum [TtfNameTableUnicodePlatformSpecificId](../../enumerations/ttfnametableunicodeplatformspecificid/)
* enum [TtfNameTableMacLanguageId](../../enumerations/ttfnametablemaclanguageid/)
* enum [TtfNameTableMSLanguageId](../../enumerations/ttfnametablemslanguageid/)
