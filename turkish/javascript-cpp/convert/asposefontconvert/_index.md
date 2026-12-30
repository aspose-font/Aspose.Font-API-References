---
title: "AsposeFontConvert"
second_title: "Aspose.Font için JavaScript aracılığıyla C++"
description: "Yazı tipini başka bir formata dönüştürür"
type: docs
weight: 10
url: /tr/javascript-cpp/convert/asposefontconvert/
---
## AsposeFontConvert function

Yazı tipini başka bir formata dönüştürür.

```js
function AsposeFontConvert(
    fileBlob,
    fileName,
    fontType,
    fontSavingFormat
)
```

| Parametre | Tür | Açıklama |
| --------- | ---- | ----------- |
| fileBlob | Blob nesnesi | Dönüştürme için kaynak yazı tipinin içeriği. |
| fileName | dize | Dosya adı. |
| fontType | FontType | Dönüştürülecek yazı tipi. |
| fontSavingFormat | FontSavingFormats | Dönüştürülecek yazı tipi formatı. |

### Dönüş Değeri

JSON nesnesi
| Alan | Açıklama |
| ----- | ----------- |
|  | errorCode | kod hatası (0 hata yok) |
|  | errorText | metin hatası ("" hata yok) |
|  | fileNameResult | sonuç dosya adı |

### Açıklamalar

Not: TTF Yazı tipi türü artık yalnızca desteklenmektedir.

### Örnekler

```js
  var fTTF2WOFF = function (e) {
    const file_reader = new FileReader();
    file_reader.onload = (event) => {
      const json = AsposeFontConvert(event.target.result, e.target.files[0].name, Module.FontType.TTF, Module.FontSavingFormats.WOFF);
      if (json.errorCode == 0) document.getElementById('output').textContent = json.fileNameResult;
      else document.getElementById('output').textContent = json.errorText;
      DownloadFile(json.fileNameResult, "woff");
    }
    file_reader.readAsArrayBuffer(e.target.files[0]);
  }
```

**Web Worker example**:
```js

  /*Create Web Worker*/
  const AsposeFontWebWorker = new Worker("AsposeFontforJS.js");
  AsposeFontWebWorker.onerror = evt => console.log(`Error from Web Worker: ${evt.message}`);
  AsposeFontWebWorker.onmessage = evt => document.getElementById('output').textContent = 
    (evt.data == 'ready') ? 'library loaded!' :
      (evt.data.json.errorCode == 0) ? `Result:\n${DownloadFile(evt.data.json.fileNameResult, "font/ttf", evt.data.params[0])}` : `Error: ${evt.data.json.errorText}`;

  /*Event handler*/
  const fOTFtoTTF = e => {
    const file_reader = new FileReader();
    file_reader.onload = event => {
      /*Convert a OTF fonts to TTF and save - Ask Web Worker*/
      AsposeFontWebWorker.postMessage({ "operation": 'AsposeFontConvert', "params": [event.target.result, e.target.files[0].name, 'Module.FontType.OTF', 'Module.FontSavingFormats.TTF'] }, [event.target.result]);
    };
    file_reader.readAsArrayBuffer(e.target.files[0]);
  };

  /*Make a link to download the result file*/
  const DownloadFile = function (filename, mime, content) {
      mime = mime || "application/octet-stream";
      var link = document.createElement("a"); 
      link.href = URL.createObjectURL(new Blob([content], {type: mime}));
      link.download = filename;
      link.textContent = filename;
      link.title = "Click here to download the file";
      document.getElementById('fileDownload').appendChild(link);
      document.getElementById('fileDownload').appendChild(document.createElement("br"));
  }

```

### Ayrıca Bakınız

* enum [FontType](../../enumerations/fonttype/)
* enum [FontSavingFormats](../../enumerations/fontsavingformats/)
