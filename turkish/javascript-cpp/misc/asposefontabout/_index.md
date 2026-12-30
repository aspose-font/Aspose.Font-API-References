---
title: "AsposeFontAbout"
second_title: "Aspose.Font için JavaScript aracılığıyla C++"
description: "Ürün hakkında bilgi al."
type: docs
url: /tr/javascript-cpp/misc/asposefontabout/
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


**Web Worker example**:
```js
  /*Create Web Worker*/
  const AsposeFontWebWorker = new Worker("AsposeFontforJS.js");
  AsposeFontWebWorker.onerror = evt => console.log(`Error from Web Worker: ${evt.message}`);
  AsposeFontWebWorker.onmessage = evt => document.getElementById('output').textContent = 
    (evt.data == 'ready') ? 'loaded!' :
      (evt.data.json.errorCode !== 0) ? `Error: ${evt.data.json.errorText}` :
                        "Product      : " + evt.data.json.product
                    + "\nVersion      : " + evt.data.json.version
                    + "\nIs licensed  : " + evt.data.json.islicensed;

  /*Event handler*/
  const onAsposeFontAbout = e => {
    /*Get info about Product - Ask Web Worker*/
    AsposeFontWebWorker.postMessage({ "operation": 'AsposeFontAbout', "params": [] }, []);
  };
```
**Simple example**:
```js
  var onAsposeFontAbout = function () {
    /*Get info about Product*/
    const json = AsposeFontAbout();
    if (json.errorCode == 0) document.getElementById('output').textContent = "Product      : " + json.product
                                                                         + "\nVersion      : " + json.version
                                                                         + "\nIs licensed  : " + json.islicensed;
    else document.getElementById('output').textContent = json.errorText;
  }
```
