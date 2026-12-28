---
title: "AsposeFontGetBasicProperties"
second_title: "Aspose.Font per JavaScript via C++"
description: "Restituisce le proprietà di base del font: nome della famiglia, stile e tipo di font."
type: docs
url: /it/javascript-cpp/metadata/asposefontgetbasicproperties/
---
## AsposeFontGetBasicProperties function

_Restituisce le proprietà di base del font: nome famiglia, stile e tipo di font._

```js
function AsposeFontGetBasicProperties(
    fileBlob,
    fileName
)
```

| Parametro | Tipo | Descrizione |
| --------- | ---- | ----------- |
| fileBlob | Oggetto Blob | Contenuto del font sorgente per la conversione. |
| fileName | string | Nome file. |

### Valore di ritorno

Oggetto JSON
| Campo | Descrizione |
| ----- | ----------- |
|  | errorCode | codice errore (0 nessun errore) |
|  | errorText | (\"\" nessun errore) |
|  | familyName | Nome famiglia del font |
|  | stile | Stile del font |
|  | fontType | Tipo di font |

### Esempi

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
