---
title: "System::Text::EncodingProvider classe"
linktitle: "EncodingProvider"
second_title: "Aspose.Font per C++"
description: "System::Text::EncodingProvider classe. Rappresenta una classe base per i provider di codifica che forniscono informazioni sulla codifica dei caratteri in C++."
type: docs
weight: 2100
url: /it/cpp/system.text/encodingprovider/
---
## EncodingProvider class


Rappresenta una classe base per i provider di codifica che forniscono informazioni sulla codifica dei caratteri.

```cpp
class EncodingProvider : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| virtual [GetEncoding](./getencoding/)(const String\&) | Restituisce la codifica associata al nome specificato. |
| virtual [GetEncoding](./getencoding/)(int) | Restituisce la codifica associata all'identificatore di pagina di codice specificato. |
## Osservazioni


Le classi derivate sovrascrivono i metodi GetEncoding per fornire supporto a codifiche di caratteri specifiche o per sovrascrivere il comportamento predefinito di risoluzione della codifica del sistema.
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
