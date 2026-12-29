---
title: "AsposeFontAbout"
second_title: "Aspose.Font pour JavaScript via C++"
description: "Obtenir des informations sur le produit."
type: docs
url: /fr/javascript-cpp/misc/asposefontabout/
---

## AsposeFontAbout function

Obtenir des informations sur le produit.

```js
function AsposeFontAbout()
```

### Valeur de retour

Objet JSON
| Champ | Description |
| ----- | ----------- |
| errorCode | code d'erreur (0 aucune erreur) |
| errorText | texte d'erreur ("" aucune erreur) |
| produit | Nom du produit |
| version | Version du produit |
| estLicencié | Le produit est licencié |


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
