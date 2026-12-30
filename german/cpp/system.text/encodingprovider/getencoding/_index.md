---
title: "System::Text::EncodingProvider::GetEncoding-Methode"
linktitle: "GetEncoding"
second_title: "Aspose.Font für C++"
description: "System::Text::EncodingProvider::GetEncoding-Methode. Gibt die mit dem angegebenen Namen verknüpfte Kodierung in C++ zurück."
type: docs
weight: 100
url: /de/cpp/system.text/encodingprovider/getencoding/
---
## EncodingProvider::GetEncoding(const String\&) method


Ermittelt die Codierung, die dem angegebenen Namen zugeordnet ist.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(const String &name)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Name | const String\& | Der Name der abzurufenden Kodierung. |

### ReturnValue

Ein Shared Pointer auf das [Encoding](../../encoding/)-Objekt, das mit dem angegebenen Namen verknüpft ist, oder nullptr, wenn die Kodierung von diesem Provider nicht unterstützt wird.
## Hinweise



Diese Methode ist dafür vorgesehen, in einer abgeleiteten Klasse überschrieben zu werden.

## Siehe auch

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## EncodingProvider::GetEncoding(int) method


Ermittelt die Codierung, die der angegebenen Code‑Seiten‑Kennung zugeordnet ist.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(int codepage)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| codepage | int | Der Codepage-Bezeichner der abzurufenden Kodierung. |

### ReturnValue

Ein Shared Pointer auf das [Encoding](../../encoding/)-Objekt, das mit der angegebenen Codepage verknüpft ist, oder nullptr, wenn die Kodierung von diesem Provider nicht unterstützt wird.
## Hinweise



Diese Methode ist dafür vorgesehen, in einer abgeleiteten Klasse überschrieben zu werden.

## Siehe auch

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
