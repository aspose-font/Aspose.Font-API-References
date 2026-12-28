---
title: "AsposeFontGetBasicProperties"
second_title: "Aspose.Font için JavaScript aracılığıyla C++"
description: "Temel yazı tipi özelliklerini döndürür: aile adı, stil ve yazı tipi türü."
type: docs
url: /tr/javascript-cpp/metadata/asposefontgetbasicproperties/
---
## AsposeFontGetBasicProperties function

_Temel yazı tipi özelliklerini döndürür: aile adı, stil ve yazı tipi türü._

```js
function AsposeFontGetBasicProperties(
    fileBlob,
    fileName
)
```

| Parametre | Tür | Açıklama |
| --------- | ---- | ----------- |
| fileBlob | Blob nesnesi | Dönüştürme için kaynak yazı tipinin içeriği. |
| fileName | dize | Dosya adı. |

### Dönüş Değeri

JSON nesnesi
| Alan | Açıklama |
| ----- | ----------- |
|  | errorCode | kod hatası (0 hata yok) |
|  | errorText | metin hatası ("" hata yok) |
|  | familyName | Yazı tipi aile adı |
|  | stil | Yazı tipi stili |
|  | fontType | Yazı tipi türü |

### Örnekler

**Web Worker example**:
```js

  /*Create Web Worker*/
  const AsposeFontWebWorker = new Worker("AsposeFontforJS.js");
  AsposeFontWebWorker.onerror = (evt) => console.log(`Error from Web Worker: ${evt.message}`);
  AsposeFontWebWorker.onmessage = (evt) => document.getElementById("output").textContent =
    evt.data == "ready"
      ? "loaded!"
      : evt.data.json.errorCode == 0
      ? "Family name : " + evt.data.json.familyName + 
          + "\nStyle: " + evt.data.json.style
          + "\nFont type: " + evt.data.json.fontType;
      : `Error: ${evt.data.json.errorText}`;

  /*Event handler*/
  const ffileFontGetInfo = e => {
    const file_reader = new FileReader();
    file_reader.onload = event => {
      /*Get info (metadata) from a Font-file - Ask Web Worker*/
      AsposeFontWebWorker.postMessage({ "operation": 'AsposeFontGetBasicProperties', "params": [event.target.result, e.target.files[0].name] }, [event.target.result]);
    };
    file_reader.readAsArrayBuffer(e.target.files[0]);
  };
```
**Simple example**:
```js
  var ffileFontGetInfo = function (e) {
    const file_reader = new FileReader();
    file_reader.onload = (event) => {
      const json = AsposeFontGetBasicProperties(event.target.result, e.target.files[0].name);
      if (json.errorCode == 0) {
        document.getElementById('output').textContent = "Family name: " + json.familyName
          + "\nStyle: " + json.style
          + "\nFont type: " + json.fontType;
      }
      else document.getElementById('output').textContent = json.errorText;
    }
    file_reader.readAsArrayBuffer(e.target.files[0]);
  }
```
