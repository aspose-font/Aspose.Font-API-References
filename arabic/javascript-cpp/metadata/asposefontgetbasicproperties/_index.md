---
title: "AsposeFontGetBasicProperties"
second_title: "Aspose.Font لـ JavaScript عبر C++"
description: "إرجاع خصائص الخط الأساسية: اسم العائلة، النمط، ونوع الخط."
type: docs
url: /ar/javascript-cpp/metadata/asposefontgetbasicproperties/
---
## AsposeFontGetBasicProperties function

_إرجاع خصائص الخط الأساسية: اسم العائلة، النمط، ونوع الخط._

```js
function AsposeFontGetBasicProperties(
    fileBlob,
    fileName
)
```

| معامل | نوع | الوصف |
| --------- | ---- | ----------- |
| fileBlob | كائن Blob | محتوى الخط المصدر للتحويل. |
| fileName | string | اسم الملف. |

### قيمة الإرجاع

كائن JSON
| حقل | الوصف |
| ----- | ----------- |
|  | errorCode | رمز الخطأ (0 لا خطأ) |
|  | errorText | نص الخطأ ("" لا خطأ) |
|  | familyName | اسم عائلة الخط |
|  | style | نمط الخط |
|  | fontType | نوع الخط |

### أمثلة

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
