---
title: "System::Text::CodePagesEncodingProvider::GetEncoding Methode"
linktitle: "GetEncoding"
second_title: "Aspose.Font für C++"
description: "System::Text::CodePagesEncodingProvider::GetEncoding Methode. Ruft die mit dem angegebenen Namen verbundene Codierung in C++ ab."
type: docs
weight: 200
url: /de/cpp/system.text/codepagesencodingprovider/getencoding/
---
## CodePagesEncodingProvider::GetEncoding(const String\&) method


Ermittelt die Codierung, die dem angegebenen Namen zugeordnet ist.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(const String &name) override
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Name | const String\& | Der Name der abzurufenden Kodierung. |

### ReturnValue

Ein Shared Pointer auf das [Encoding](../../encoding/)-Objekt, das mit dem angegebenen Namen verknüpft ist, oder nullptr, wenn die Kodierung von diesem Provider nicht unterstützt wird.
## Hinweise



Überschreibt die Basisklassen‑Methode, um eine Codepage‑spezifische Codierungsauflösung bereitzustellen.

## Siehe auch

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## CodePagesEncodingProvider::GetEncoding(int) method


Ermittelt die Codierung, die der angegebenen Code‑Seiten‑Kennung zugeordnet ist.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(int codepage) override
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| codepage | int | Der Codepage-Bezeichner der abzurufenden Kodierung. |

### ReturnValue

Ein Shared Pointer auf das [Encoding](../../encoding/)-Objekt, das mit der angegebenen Codepage verknüpft ist, oder nullptr, wenn die Kodierung von diesem Provider nicht unterstützt wird.
## Hinweise



Überschreibt die Basisklassen‑Methode, um eine Codepage‑spezifische Codierungsauflösung bereitzustellen.

## Siehe auch

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
