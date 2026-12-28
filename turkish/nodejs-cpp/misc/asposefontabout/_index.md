---
title: "AsposeFontAbout"
second_title: "Aspose.Font için Node.js aracılığıyla C++"
description: "Ürün hakkında bilgi al."
type: docs
url: /tr/nodejs-cpp/misc/AsposeFontAbout/
---

## AsposeFontAbout function

Ürün hakkında bilgi al.

```js
function AsposeFontAbout()
```

### Dönüş değeri

JSON nesnesi
| Alan | Açıklama |
| ----- | ----------- |
| errorCode | kod hatası (0 hata yok) |
| errorText | metin hatası ("" hata yok) |
| ürün | Ürün adı |
| sürüm | Ürün sürümü |
| islicensed | Ürün lisanslıdır |


## Örnek
**Common js modules**:
```js
const AsposeFont = require('asposefontnodejs');

const font_file = "./fonts/Lora-Regular.ttf";

console.log("Aspose.Font for Node.js via C++ examples.");

AsposeFont().then(AsposeFontModule => {

    json = AsposeFontModule.AsposeFontAbout();
    console.log("AsposeFontAbout => %O",  json.errorCode == 0 ? JSON.parse(JSON.stringify(json).replace('"errorCode":0,"errorText":"",','')) : json.errorText);
});
```
**ECMAScript\ES6 js modules:**:
```js
import AsposeFont from 'asposefontnodejs';

const font_file ="./fonts/arial.ttf";

console.log('Aspose.Font for Node.js via C++ example');

const AsposeFontModule = await AsposeFont();

//AsposeFontAbout - Get info about Product
const json = AsposeFontModule.AsposeFontAbout();
console.log("AsposeFontAbout => %O",  json.errorCode == 0 ? JSON.parse(JSON.stringify(json).replace('"errorCode":0,"errorText":"",','')) : json.errorText);
```
